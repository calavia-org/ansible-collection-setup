# git

Install and configure git with LFS support, user identity, aliases, protocol mappings, and GPG signing.

## Requirements

- Ansible 2.19+
- `pkg` or `brew` package manager (platform-dependent)

## Role Variables

### Installation

| Variable | Default | Description |
|----------|---------|-------------|
| `git_installer` | `pkg` | Package manager to use: `pkg` or `brew` |
| `git_privilege_escalation` | `true` | Use `become` for package installation |
| `git_os_pkgs` | `[git]` | OS packages to install |

### Git LFS

| Variable | Default | Description |
|----------|---------|-------------|
| `git_lfs_enable` | `false` | Install git LFS extension |
| `git_lfs_os_pkgs` | `[git-lfs]` | LFS OS packages to install |

### GitHub CLI

| Variable | Default | Description |
|----------|---------|-------------|
| `git_gh_enable` | `false` | Install GitHub CLI (`gh`) |
| `git_gh_os_pkgs` | `[gh]` | GitHub CLI OS packages to install |

### Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `git_sys_config` | `/etc/gitconfig` | System-level gitconfig path (requires escalation) |
| `git_usr_config` | `~/.gitconfig` | User-level gitconfig fallback path |
| `git_user_name` | `Jorge Calavia` | Git user name for commits |
| `git_user_email` | `1184336+jcalavia@users.noreply.github.com` | Git user email for commits |
| `git_core_editor` | `nvim` | Default editor for git |
| `git_pager` | `''` | Pager for git output (empty = git default) |
| `git_default_branch` | `main` | Default branch name for `git init` |
| `git_pull_rebase` | `false` | Set pull strategy to rebase |
| `git_merge_tool` | `nvimdiff` | Merge tool for conflict resolution |
| `git_merge_autosquash` | `true` | Enable `--autosquash` by default |
| `git_skip_configure` | `false` | Skip gitconfig deployment entirely |

### Aliases

| Variable | Default | Description |
|----------|---------|-------------|
| `git_aliases` | (see below) | Dict of git aliases (key = alias, value = command) |

Default aliases:

```yaml
git_aliases:
  st: status -sb
  ci: commit
  br: branch
  co: checkout
  df: diff
  dc: diff --cached
  lg: log --oneline --decorate --graph -20
  amend: commit --amend --no-edit
  undo: reset HEAD~1 --mixed
  last: log -1 HEAD
  unstage: reset HEAD --
  delete: branch -d
```

### Protocol Map

| Variable | Default | Description |
|----------|---------|-------------|
| `git_config_protocol_map` | (see below) | URL rewrite rules for git protocol |

Default protocol mappings:

```yaml
git_config_protocol_map:
  - url: 'ssh://git@github.com'
    insteadOf: 'git://github.com'
  - url: 'ssh://git@gist.github.com'
    insteadOf: 'git://gist.github.com'
```

### GPG Signing

| Variable | Default | Description |
|----------|---------|-------------|
| `git_gpg_sign` | `false` | Enable GPG signing of commits and tags |
| `git_gpg_key` | `''` | GPG key ID to use for signing |

### Include

| Variable | Default | Description |
|----------|---------|-------------|
| `git_include_config` | `''` | Path to an additional gitconfig to include |

### Bot Identity

| Variable | Default | Description |
|----------|---------|-------------|
| `git_bot_enable` | `false` | Enable a scoped bot identity + ssh alias |
| `git_bot_name` | `opencode-bot-calavia-org` | Author name for bot commits |
| `git_bot_email` | `279512509+opencode-bot-calavia-org@users.noreply.github.com` | Author email for bot commits |
| `git_bot_gitdir` | `~/Development/Github/` | Directory scope for the conditional include (trailing slash = recursive) |
| `git_bot_include` | `~/.gitconfig.calavia-bot` | Bot identity file (deployed by the role) |
| `git_bot_ssh_host` | `github.com-bot` | SSH host alias used for bot remotes |
| `git_bot_ssh_hostname` | `github.com` | Real host behind the alias |
| `git_bot_ssh_user` | `git` | SSH user |
| `git_bot_ssh_identityfile` | `~/.ssh/opencode_bot` | Bot SSH key (must already exist) |
| `git_bot_ssh_config` | `~/.ssh/config` | SSH config file to update |

When `git_bot_enable: true`, the role:

1. Adds an `[includeIf "gitdir:..."]` section to the main gitconfig, so any repo
   under `git_bot_gitdir` picks up the bot identity **while the human identity
   stays in effect everywhere else**.
2. Deploys the bot identity file (`git_bot_include`) with the bot `user` block and
   a `url insteadOf` rewrite routing `github.com` remotes to the `github.com-bot`
   alias within that directory.
3. Writes a marked `Host github.com-bot` block into `git_bot_ssh_config`, so pushes
   from the scoped directory use the bot key. The block sets `IdentitiesOnly yes`
   and `IdentityAgent none` so a cached human key in the macOS keychain/ssh-agent
   does not take precedence over the bot key.

The bot key itself is **not** created by this role (it is a secret); generate it
once and place it at `git_bot_ssh_identityfile` before enabling.

## Dependencies

None.

## Example Playbook

```yaml
- hosts: all
  collections:
    - calaviaorg.setup
  roles:
    - role: git
      git_skip_configure: false
      git_user_name: 'Your Name'
      git_user_email: 'you@example.com'
      git_lfs_enable: true
      git_gpg_sign: true
      git_gpg_key: 'ABC123DEF456'
```

## Platform Support

- Ubuntu (focal+)
- macOS (Darwin) — uses `brew` installer, automatically sets `git_privilege_escalation: false`

## License

GPL-3.0-only

## Author

Jorge Calavia <jorge@calavia.org>
