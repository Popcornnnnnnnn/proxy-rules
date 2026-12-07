# Proxy Rules

**English** · [简体中文](README.zh-CN.md)

Public Clash and Shadowrocket routing rules across macOS, Windows, iOS, and Android.
Contains **only** rules and credential-free generation scripts — zero proxy nodes, subscription URLs, or keys.

> **Source of truth:** Rules are authored on the primary MacBook Pro in Clash Verge's override and mirrored here for public clients. See [AGENTS.md](AGENTS.md) for agent workflow rules.

## Apply or sync with your AI agent

Let **Claude Code, Codex, Cursor, or any coding agent** wire up the right rule file for your platform (Clash Verge, Shadowrocket, Windows, or Android) and validate with `mihomo -t`:

```text
Inspect https://github.com/Popcornnnnnnnn/proxy-rules (including AGENTS.md and platform READMEs). Ask which device/client I am setting up (macOS Clash Verge, Windows Clash, iOS Shadowrocket, or Android Clash Meta), then apply or generate the rules safely, validate them (`mihomo -t` on Mac), and never commit or expose any proxy nodes or subscription URLs.
```

## Sync Flow

```mermaid
flowchart LR
    A["Primary Mac (Clash Override)"] -->|"sync-mac.py --export --write"| B["proxy-rules (GitHub)"]
    B -->|"jsDelivr CDN"| C["Windows · iPhone / iPad"]
    A -->|"SSH (--from-peer)"| D["Secondary Mac (Global Extend Script)"]
    B -->|"sync-mac.py (secondary fallback)"| A
```

## Layout

| Path | Purpose | Clients |
| --- | --- | --- |
| `clash/rules.yaml` | Canonical Clash routing rules | Clash Verge, Clash for Windows, Android generator |
| `shadowrocket/` | Shadowrocket configuration fragment | Shadowrocket on iPhone / iPad |
| `build-android.py` | Merges rules with a private local subscription file | Clash Meta for Android |

<details>
<summary><strong>Manual sync workflows &amp; commands (for agents or manual setup)</strong></summary>

## Workflows

### 1. Publish Primary Mac Changes to GitHub
Exports the primary Mac's Clash override while stripping local-only rules (`profiles/codex-local-rules.json`) and reversing AI-node remapping:

```sh
python3 sync-mac.py --export          # preview diff
python3 sync-mac.py --export --write  # rewrite clash/rules.yaml
git diff -- clash/rules.yaml
git add -- clash/rules.yaml && git commit -m "Update rules" && git push
```

### 2. Mirror Full Rules to Secondary Mac (SSH)
Reads live + generated rules over SSH, updates the receiving Mac's Global Extend Script (`config.rules`), validates with `mihomo -t`, and reloads Clash (skips reload if unchanged):

```sh
python3 sync-mac.py --from-peer source-mac --check
python3 sync-mac.py --from-peer source-mac
```

### 3. Apply Repo Edits Back to Primary Mac
Use only when `clash/rules.yaml` was edited directly in Git:

```sh
git pull --ff-only
python3 sync-mac.py --check           # validate with mihomo -t
python3 sync-mac.py                   # merge, back up to backups-codex, and reload
```

</details>

## Public CDN & Known Differences

Windows and iOS pull updates from jsDelivr (clients must re-apply config after updates):

```text
https://cdn.jsdelivr.net/gh/Popcornnnnnnnn/proxy-rules@main/<file-path>
```

| Traffic | Clash (`clash/rules.yaml`) | Shadowrocket (`shadowrocket.conf`) |
| --- | --- | --- |
| Steam API / checkout | `DIRECT` | `DIRECT` |
| Other Steam domains | `PROXY` | Several `DIRECT` |
| `featureassets.org` | `DIRECT` | `🤖AI美国节点` |

See [clash/README.md](clash/README.md), [shadowrocket/README.md](shadowrocket/README.md), and [android/README.md](android/README.md) for client setup.
