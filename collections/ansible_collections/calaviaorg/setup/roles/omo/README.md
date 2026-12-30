# omo

Configure [Oh-My-OpenAgent](https://github.com/code-yeongyu/oh-my-openagent) (OMO)
across coding-agent harnesses (OpenCode, Codex, Claude Code, Senpi). The role
deploys the OMO runtime config (`~/.omo/omo.jsonc` and
`~/.omo/agent/settings.json`) and, optionally, fans out a shared `agent-context`
git payload into each harness.

The role is harness-neutral: it manages OMO's own files and a generic payload
fan-out. It does not install the `omo` binary or any specific harness.

## Requirements

- Ansible 2.19+
- `git` (used to clone the payload; `ansible.builtin.git` requires it)
- The `omo` binary, when `omo_sync_payload` triggers a reload (best-effort only)

## Role Variables

### Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `omo_config_dir` | `~/.omo` | OMO config directory |
| `omo_skip_configure` | `false` | Skip config deployment and payload sync |
| `omo_bin` | `omo` | OMO CLI binary for the reload handler |

### Model routing

| Variable | Default | Description |
|----------|---------|-------------|
| `omo_disabled_providers` | `[github-copilot]` | Providers disabled globally |
| `omo_agent_fallbacks` | _see defaults_ | Agent delegation fallback chains |
| `omo_category_fallbacks` | _see defaults_ | Category delegation fallback chains |
| `omo_thinking_levels` | `{opencode-go/minimax-m3: low}` | `modelThinkingLevels` hints |
| `omo_last_on_thinking_levels` | `{opencode-go/minimax-m3: low}` | `modelLastOnThinkingLevels` hints |

`omo_agent_fallbacks` and `omo_category_fallbacks` mirror the live
`~/.omo/omo.jsonc` delegation structure. All `github-copilot/*` fallback entries
are omitted because `omo_disabled_providers` already filters that provider,
leaving no dead hops in the chains.

### Agent-context payload

| Variable | Default | Description |
|----------|---------|-------------|
| `omo_payload_repo` | `https://github.com/calavia-org/agent-context.git` | Payload git remote |
| `omo_payload_version` | `main` | Branch/tag to check out |
| `omo_payload_cache_dir` | `~/.cache/agent-context` | Local clone location |
| `omo_sync_payload` | `true` | Clone and fan out the payload |
| `omo_payload_subdirs` | `[context, commands, skills, agents]` | Payload dirs to fan out |
| `omo_context_targets` | `[{path: ~/.config/opencode/context, subdir: context}]` | Fan-out destinations |

Set `omo_sync_payload: false` to exercise the role before the `agent-context`
remote exists.

### Governance rules

| Variable | Default | Description |
|----------|---------|-------------|
| `omo_governance_repo` | `https://github.com/calavia-org/org-standards.git` | Governance git remote |
| `omo_governance_version` | `main` | Branch/tag to check out |
| `omo_governance_cache_dir` | `~/.cache/org-standards` | Local clone location |
| `omo_governance_config_dir` | `~/.config/calavia-org` | Neutral config home for the canonical `AGENTS.md` |
| `omo_sync_governance` | `true` | Clone and deploy the governance rules |
| `omo_governance_targets` | `{opencode: .config/opencode/AGENTS.md, claude: .claude/CLAUDE.md, codex: .codex/AGENTS.md}` | Per-harness symlink targets (relative to `$HOME`) |

The role clones `org-standards`, writes `github-harness/AGENTS.md` to
`omo_governance_config_dir/AGENTS.md`, and symlinks each harness's native global
rules file to it. Harnesses auto-load their global file on every session, so the
org-wide rules apply regardless of working directory — no relative `../AGENTS.md`
paths.

### Fan-out targets

`omo_context_targets` is a list of dicts:

- `path` (required): destination directory.
- `subdir` (optional): restrict the sync to a single payload subdir, copying its
  contents directly into `path` (flat). When omitted, all four `omo_payload_subdirs`
  are copied under `path/<name>/`.

The default fans out all four payload subdirs — `context`, `skills`, `commands`,
and `agents` — into OpenCode's config directory. This is how org-wide **skills**
reach every machine: `agent-context` is the single source, and each subdir is
copied into the harness's native location. To fan out to other harnesses, add
entries such as:

```yaml
omo_context_targets:
  - path: '{{ ansible_env.HOME }}/.config/opencode/context'
    subdir: context
  - path: '{{ ansible_env.HOME }}/.config/opencode/skills'
    subdir: skills
  - path: '{{ ansible_env.HOME }}/.config/opencode/command'
    subdir: commands
  - path: '{{ ansible_env.HOME }}/.config/opencode/agent'
    subdir: agents
```

## Handlers

`Reload OMO config` runs `{{ omo_bin }} host ensure` after config or payload
changes. OMO reads `omo.jsonc` and `settings.json` at session start; ensuring the
shared host daemon is current is the closest live reload. It is best-effort
(`changed_when`/`failed_when` are suppressed) because the daemon may legitimately
be stopped.

## Notes

Both config files are deployed **merge-preserving**: the role reads any existing
file and overlays only the keys it manages. `~/.omo/agent/settings.json` gains
`modelThinkingLevels`/`modelLastOnThinkingLevels` while OMO-managed keys
(`changelogSeen`, `tipsHistory`, `defaultProvider`, `defaultModel`) are left
intact. `~/.omo/omo.jsonc` gains `disabled_providers` + `[opencode]` delegation
chains while `runtime_fallback` and `_migrations` are preserved. On a fresh
install (no existing file) the overlay starts from `{}`.

## Example Playbook

```yaml
- hosts: all
  collections:
    - calaviaorg.setup
  roles:
    - role: omo
      omo_sync_payload: false
```

## Platform Support

- macOS (Darwin)
- Ubuntu (focal+)
- Debian (bookworm)

## License

GPL-2.0-or-later

## Author

Jorge Calavia <jorge@calavia.org>
