---
name: honeyhive-cli
description: >
  HoneyHive CLI install, discovery, and usage reference. Shared by
  honeyhive-instrument, honeyhive-evaluate, and honeyhive-improve skills.
  Use to install the CLI, discover commands, inspect schemas, and file
  doc-gap issues.
license: MIT
metadata:
  version: "0.2.0"
  homepage: https://docs.honeyhive.ai
---

# HoneyHive CLI

## Install

- **macOS:** `brew install honeyhiveai/tap/honeyhive`
- **Linux / CI / WSL:** `curl -fsSL https://github.com/honeyhiveai/honeyhive-cli/releases/latest/download/install.sh | sh` (requires glibc — works on Ubuntu, Debian, Fedora, RHEL, WSL; does **not** work on Alpine/musl)

## Discovery

- `honeyhive --help` — top-level namespaces and global flags
- `honeyhive <namespace> --help` — subcommands (e.g. `honeyhive events --help`)

## Schema Introspection

When a command accepts file input or structured arguments:

- `honeyhive <command> --show-file-schema` — JSON schema for file-based input
- `honeyhive <command> --show-argument-schema <argument-name>` — JSON schema for a specific structured argument (use the argument name without the `--` prefix)

Use these instead of guessing flags or payload shapes.

## HoneyHive keys and project

This section is the same in every HoneyHive skill, because a skill is often installed without the others.

Read these from the environment. Never write a key into a file.

| Variable | What it holds | What uses it |
|---|---|---|
| `HH_DATA_PLANE_API_KEY` | A data plane API key | Every `honeyhive` command and HTTP call that reads or manages project data, and `evaluate()` |
| `HH_INGESTION_API_KEY` | An ingestion API key | The user's application when it sends traces and events, `honeyhive` commands that send events or sessions, and `evaluate()` |
| `PROJECT_ID` | The project's ID, under the name the HoneyHive docs use | `--project-id`, and the `/v1/projects/{project_id}/` path |
| `HH_DATA_PLANE_URL` | The deployment URL for the CLI and the TypeScript client (`HH_API_URL` for the Python SDK) | Every call, to reach the right deployment |

If one this skill needs is missing, stop and send the user to <https://docs.honeyhive.ai/v2/introduction/ai-coding-agents#set-up-runtime-prerequisites>. It lists what the data plane key needs and how to create both keys. A key's value is shown once, when the key is created, so it cannot be looked up later.

- **Name the project on every call.** Pass `--project-id` on every `honeyhive` command that takes it, and use the `/v1/projects/{project_id}/...` path on every HTTP call that reads or manages data. A data plane key does not work without it.
- **Which project.** When the request names a project, use that ID: a prompt that gives one, or a HoneyHive URL the user pasted (`/p/<project_id>/...`). Otherwise use `PROJECT_ID`.
- **One project for writes and reads.** An ingestion key belongs to one project, and the application's traces go there, whatever project the reads name. The key does not show which project that is, so you cannot check it yourself. Before work that sends traces and then reads them back, ask the user to confirm that the ingestion key belongs to the project you will read. Work that only reads uses no ingestion key, so this rule does not apply to it.
- **A 404 can mean the key.** A data plane key holds only the permissions chosen when it was created, and they cannot be changed afterward. A call the key does not permit returns 404. So does a key that is unknown, revoked, or expired, a wrong project ID, and a wrong URL. The response is the same in every case, so it does not say which one happened. When a call returns 404, tell the user which call failed, and stop, so they can check the key, the project ID, and the URL. Do not try other commands to get around it. Run the fewest commands the request needs.

## Sanity Check

Before any skill that depends on HoneyHive, confirm the CLI is working and credentials are valid. Run these checks in order; stop on first failure.

1. **CLI installed?** `honeyhive --help` must succeed. If not, install per the instructions above.
2. **Env vars set?** `HH_DATA_PLANE_API_KEY` and `HH_DATA_PLANE_URL` must be in the environment (never hardcoded in source), and `PROJECT_ID` too unless the request names its project. If one is missing, stop and send the user to the docs page in [HoneyHive keys and project](#honeyhive-keys-and-project). For the URL of a dedicated deployment, see [references/dedicated-deployments.md](references/dedicated-deployments.md).
3. **API reachable?** Run a single authenticated probe:
   ```bash
   honeyhive events search --project-id "$PROJECT_ID" --filters '[]' --limit 1 --page 1
   ```
   A valid JSON response (array or `{"events":[...]}`) = good. An error = stop and surface. `API error 404: Not found` is how a refused key shows up, as well as a wrong project ID or URL. When the request names a project, put that ID in place of `$PROJECT_ID`, because an empty project ID returns the same 404. An unknown-option error for `--project-id` means the installed CLI is too old for that command, so tell the user. Most commands take the flag from CLI 1.9.0, `metrics list` from 1.11.0, and the other `metrics` and `metric-versions` commands from 1.12.0. If the CLI is not installed, fall back to curl. See [references/network-validation.md](references/network-validation.md) for the exact command and status-code table.
On failure at any step, surface the exact error and stop. Do not proceed into skill-specific work with broken credentials or connectivity.

The sanity check produces: `status` (pass/fail), `hh_data_plane_url`, `deployment_type`, and `probe_method`. The **calling skill** decides whether and where to persist these (e.g. `honeyhive-instrument` writes `state/network-validation.json`; other skills may not need state files).

## Doc-Gap Filing

When a skill hits missing CLI coverage, incomplete docs, or an unsupported framework/integration, file automatically:

```bash
gh issue create --repo honeyhiveai/skills \
  --title "Doc gap: <short description>" \
  --body "**Skill:** <skill-name>
**CLI/SDK version:** <detected version>
**Framework:** <framework and version>
**Gap:** <what is missing>
**Workaround:** <what was done instead>"
```

Report the created issue URL to the user.
