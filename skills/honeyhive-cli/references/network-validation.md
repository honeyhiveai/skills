# Network validation — curl fallback

This reference covers the **curl fallback** for when the HoneyHive CLI is not installed. The primary path is the [honeyhive-cli sanity check](../SKILL.md#sanity-check) which runs `honeyhive events search` directly.

> **Hard rule: do not proceed to runtime validation until reachability succeeds.** A wrong URL, wrong key, or blocked egress means every later step is rebuilding sand.

## Environment variables

- `HH_DATA_PLANE_API_KEY`: a data plane API key. **Must come from an env var, never a literal in code.**
- `PROJECT_ID`: the ID of the project the key reads. Use the project ID that comes with the request when there is one.
- `HH_DATA_PLANE_URL` — deployment host. Multi-tenant default: `https://api.dp1.us.honeyhive.ai`; dedicated and self-host customers have their own. See [`dedicated-deployments.md`](dedicated-deployments.md).

If one is missing, direct the user to https://docs.honeyhive.ai/v2/introduction/ai-coding-agents#set-up-runtime-prerequisites.

## Curl reachability check (fallback when CLI is not installed)

```bash
curl -sS -o /dev/null -w "HTTP %{http_code}\n" \
  -X POST \
  -H "Authorization: Bearer $HH_DATA_PLANE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"filters":[],"limit":1,"page":1}' \
  "${HH_DATA_PLANE_URL:-$HH_API_URL}/v1/projects/$PROJECT_ID/events/search"
```

When the request names a project, put that ID in the URL in place of `$PROJECT_ID`. An empty project ID returns 404.

Interpretation:

| Result | Meaning | Action |
|---|---|---|
| `HTTP 200` | URL reachable, key valid for this project | Proceed to Phase 0 runtime validation |
| `HTTP 404` | One of four things. The key is unknown, revoked, expired, or not a data plane key. The key's permissions or its scope do not cover this call. `PROJECT_ID` is wrong. The URL path or host is wrong. The response is the same in all four cases | Stop. Tell the user the probe returned 404, and ask them to check the key, the project ID, and `HH_DATA_PLANE_URL` (no trailing slash, correct subdomain) |
| `HTTP 000` / connection error | Egress blocked, DNS failure, or wrong host entirely | Stop — surface to the user; their network team may need to allow `:443` outbound to the host |
| `curl: (60)` SSL cert error | Self-host using a custom CA | See TLS cert chain section below |

Run the check exactly once. Do **not** retry on failure — surface the exact `curl` output and stop.

## TLS cert chain (self-host only)

If the user is on self-host and `curl` returns SSL errors, the runtime needs a custom CA bundle:

```bash
curl -v "${HH_DATA_PLANE_URL:-$HH_API_URL}/v1/events/search" 2>&1 | grep -E 'SSL|TLS|verify|certificate'
```

If "self signed certificate" or "unable to get local issuer certificate" appears, surface to the user. The fix depends on the deployment type:

**Self-hosted deployments:** The TLS certificate is issued for the customer's own domain. The customer's internal CA that signed that certificate must be trusted by the runtime where the SDK or collector runs. Ask the infrastructure or security team for that CA certificate bundle (often a `.pem` or `.crt` file). In corporate environments, check if the package manager or IT department distributes it (e.g., `/etc/ssl/certs/ca-certificates.crt` on Debian, or a custom path set by IT).

**Multi-tenant / dedicated deployments:** HoneyHive uses publicly trusted certificates (Let's Encrypt / AWS ACM), so no custom CA is needed under normal circumstances. However, corporate proxies that MITM outbound TLS connections will re-sign traffic with the proxy's own CA — in that case the proxy's CA certificate must be trusted by the runtime, just like a self-host CA would be.

To surface the exact hostname the network team needs to inspect or whitelist:

```bash
echo "${HH_DATA_PLANE_URL:-$HH_API_URL}" | sed 's|https://||'
```

Give the network team that hostname so they can verify the certificate chain, add firewall rules for `:443` egress, and — if a MITM proxy is in the path — confirm which CA the proxy uses to re-sign.

Configuration by runtime:
- For Python apps: `REQUESTS_CA_BUNDLE` / `SSL_CERT_FILE` env var pointing at the custom CA.
- For Node apps: `NODE_EXTRA_CA_CERTS` env var.
- For native OTel collectors: the exporter's `tls.ca_file` config.

Do not silently proceed with TLS verification disabled — surface as a finding and let the user wire the cert chain.

## Common failures (and how to read them)

- **404 with HH_DATA_PLANE_URL pointing at a dedicated tenant but key minted on multi-tenant** (or vice versa). Most common cause of "I copied the snippet from docs and it doesn't work" for dedicated customers. Confirm key + URL came from the same UI.
- **`curl` returns 200 but instrumentation later silently drops spans.** Likely a *different* env var setup at runtime than the one you tested with — check the user's process actually receives `HH_INGESTION_API_KEY` (e.g., docker-compose `env_file:`, k8s `envFrom:`, systemd `EnvironmentFile`). The validation curl ran in the user's shell; the app may run in a different env.
- **404 on a key that "used to work."** The key was revoked, or it expired. A data plane key expires on the date chosen when it was created.
- **Connection error from inside a container/k8s pod but not from the user's laptop.** Egress policy blocks outbound `:443` to the HoneyHive host. Surface the URL + port to the user's network team; the skill can't fix this.

