# opencode

Install and configure [OpenCode](https://opencode.ai) with plugin support.

## Requirements

- Ansible 2.19+
- `brew` package manager (macOS) or `apt` (Linux)
- `git` (installed via dependency)

## Role Variables

### Installation

| Variable | Default | Description |
|----------|---------|-------------|
| `opencode_installer` | `binary` | Installation method: `binary`, `pkg`, or `brew` |
| `opencode_version` | `1.19.6` | Specific version to install (binary installer only); pinned for OMO plugin compatibility |
| `opencode_privilege_escalation` | `true` | Use `become` for package installation |
| `opencode_os_pkgs` | `[opencode]` | OS packages to install |

### Plugins

Each plugin has an explicit enable toggle. When enabled, the role runs a dedicated task file that follows the upstream install instructions.

| Variable | Default | Description |
|----------|---------|-------------|
| `opencode_engram_enable` | `true` | Enable the Engram memory plugin |
| `opencode_opentmux_enable` | `false` | Enable the OpenTmux tmux integration plugin |
| `opencode_omo_plugin_enable` | `true` | Enable the Oh-My-OpenAgent (OMO) plugin |

### Engram Configuration

When `opencode_engram_enable` is `true`:

| Variable | Default | Description |
|----------|---------|-------------|
| `opencode_engram_mcp_command` | `["engram", "mcp", "--tools=agent"]` | MCP server command |
| `opencode_engram_mcp_enabled` | `true` | MCP server enabled flag |
| `opencode_engram_mcp_type` | `local` | MCP server type |

Engram installation per platform:
- **macOS**: `brew install gentleman-programming/tap/engram`
- **Linux**: `go install github.com/Gentleman-Programming/engram/cmd/engram@latest`

The role also copies the bundled `engram.ts` plugin file and installs the `@opencode-ai/plugin` npm package.

### GitHub MCP Configuration

When `opencode_github_mcp_enable` is `true`, the role configures `github_bot` and `github_human` remote MCP servers in `opencode.json` and denies `gh` via `permission.bash`.

| Variable | Default | Description |
|----------|---------|-------------|
| `opencode_github_mcp_enable` | `true` | Configure GitHub MCP servers and shell env loading |
| `opencode_github_mcp_url` | `https://api.githubcopilot.com/mcp/` | Remote GitHub Copilot MCP endpoint |
| `opencode_github_mcp_oauth` | `false` | Enable OAuth instead of bearer token headers |
| `opencode_github_bot_token_env` | `OPENCODE_BOT_TOKEN` | Env var name for the bot token |
| `opencode_github_human_token_env` | `HUMAN_TOKEN` | Env var name for the human token |
| `opencode_env_file` | `{{ opencode_config_dir }}/.env` | Local secret file (mode 0600, never managed by this role) |
| `opencode_env_shell_rc` | `~/.zshrc` | Shell rc file that exports `opencode_env_file` |
| `opencode_env_shell_source_enable` | `true` | Add the managed shell rc export block |

OpenCode's released binary sets `autoloadDotenv: false`, so `{env:VAR}` in `opencode.json` is substituted from `process.env` only. The role adds an idempotent shell rc block that sources `opencode_env_file` before OpenCode starts; token values are never committed. OpenCode 2 loads `oh-my-openagent` as a notice-only plugin, so `opencode_version` is pinned to `1.19.6` until OpenCode 2 / OMO compatibility lands.

### OpenTmux Configuration

When `opencode_opentmux_enable` is `true`:

| Variable | Default | Description |
|----------|---------|-------------|
| `opencode_opentmux_package` | `opentmux` | npm package name |
| `opencode_opentmux_tmux_tpm_enable` | `false` | Enable TPM plugin management in the tmux role dependency |

OpenTmux is installed via `npm install -g opentmux`. The role also includes the `tmux` role to install and configure tmux as a dependency. By default, TPM is disabled since OpenTmux provides its own integration.

### OMO Configuration

When `opencode_omo_plugin_enable` is `true`:

| Variable | Default | Description |
|----------|---------|-------------|
| `opencode_omo_plugin` | `oh-my-openagent@latest` | OpenCode plugin spec (auto-installed by OpenCode) |

The OMO plugin is listed in the `plugin` array of `opencode.json`. OpenCode
auto-installs plugins from that array, so no separate npm/bun install task is
required. OMO's own configuration (`~/.omo/omo.jsonc` and
`~/.omo/agent/settings.json`) is managed by the dedicated `omo` role.

### Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `opencode_config_dir` | `~/.config/opencode` | OpenCode config directory |
| `opencode_cli_config` | `{}` | Reserved CLI-specific overrides |
| `opencode_tui_config` | `{}` | Reserved TUI-specific overrides |
| `opencode_skip_configure` | `false` | Skip all plugin and config deployment |

## Dependencies

- `git` role (soft dependency for npm install operations)

## Example Playbook

```yaml
- hosts: all
  collections:
    - calaviaorg.setup
  roles:
    - role: opencode
      opencode_engram_enable: true
      opencode_opentmux_enable: true
```

## Platform Support

- macOS (Darwin) — uses `brew` installer
- Ubuntu (focal+)

## License

GPL-2.0-or-later

## Author

Jorge Calavia <jorge@calavia.org>
