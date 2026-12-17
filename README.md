# CodeCli

[![License](https://img.shields.io/github/license/Mmx233/CodeCli)](https://github.com/Mmx233/CodeCli/blob/main/LICENSE)
[![Release](https://img.shields.io/github/v/release/Mmx233/CodeCli?color=blueviolet&include_prereleases)](https://github.com/Mmx233/CodeCli/releases)

Clone Git repositories and open projects in an IDE, terminal, or browser.

## :package: Install

Install Git and make sure `git` is on your `PATH` to clone or update repositories.

### Scoop

```powershell
scoop bucket add mmx233 https://github.com/Mmx233/ScoopBucket
scoop install mmx233/code-cli
```

### Homebrew

```shell
brew install mmx233/tap/code-cli
```

### From Binary

Download the `.tar.gz` archive from the
[latest release](https://github.com/Mmx233/CodeCli/releases/latest).
Extract it and place `code` (`code.exe` on Windows) in a directory on your `PATH`.

## :computer: Usage

### Open projects

```sh
code open Mmx233/CodeCli                  # clone if absent, then open IDE
code Mmx233/CodeCli                       # shorthand for open
code open . --ide goland                 # explicit launcher
code open Mmx233/CodeCli --terminal
code open Mmx233/CodeCli --web             # repository homepage; no clone
```

`code <target>` is shorthand for `code open <target>`. Omit the target to use the
current directory. `--web`, `--terminal` and `--ide` are mutually exclusive.

### Clone and update repositories

```sh
code clone Mmx233/CodeCli                 # clone or reuse; print checkout path
code clone Mmx233/CodeCli --fetch          # update refs only
code clone Mmx233/CodeCli --pull           # fast-forward-only pull
code clone Mmx233/CodeCli --rebase         # pull with rebase
code clone . --pull                       # update an existing local Git root
```

Clone reuses existing checkouts by default. Its update flags are mutually exclusive.
`--pull` only fast-forwards. Pull and rebase require a clean branch with an upstream.
Conflicts remain for manual resolution.

### Find a checkout

```sh
code pwd                                  # current directory
code pwd Mmx233/CodeCli                    # existing directory; never clone
# Change the current shell directory only after successful resolution
dir=$(code pwd Mmx233/CodeCli) && cd "$dir"
```

### Help and shell completion

```sh
code --help
code --version                            # also -v
code completion zsh                       # also bash, fish, powershell
```

## :file_folder: Targets and storage

Configure `default.username` to use a bare repository name. Examples:

| Input                                             | Meaning                                |
|---------------------------------------------------|----------------------------------------|
| `CodeCli`                                         | default Git host/default owner/CodeCli |
| `Mmx233/CodeCli`                                  | default Git host/Mmx233/CodeCli        |
| `github.com/Mmx233/CodeCli`                       | explicit host/owner/repo               |
| `Mmx233/CodeCli/internal`                         | GitHub repository subdirectory         |
| `https://github.com/Mmx233/CodeCli.git`           | HTTPS remote                           |
| `ssh://git@github.com/Mmx233/CodeCli.git`         | SSH remote                             |
| `git@github.com:Mmx233/CodeCli.git`               | SCP-style SSH remote                   |
| `.`, `..`, `./folder`, `../folder`, absolute path | local directory                        |

Use `./name` for a local directory; bare names always mean repository shorthand. Windows drive and UNC paths are also supported. Remote subdirectories are currently supported only for GitHub, and `--web` opens the repository homepage.

Projects are stored under `<projectDir>/<host>/<owner>/<repo>`. GitHub identities ignore case: existing directories are reused, new names are lowercase, and duplicate case variants produce an error. Other hosts and local paths retain their own case rules.

Clone never overwrites an existing destination or deletes the final checkout on failure.

## :gear: Configuration

Configuration lives in `~/.CodeCli.yaml`. A missing file uses defaults; only explicit configuration changes write it.

```sh
code config get
code config get default.username
code config set default.username Mmx233
code config set default.idea goland
code config set storage.projectDir /absolute/path/to/projects
code config unset default.idea
```

`set` changes scalar keys shown below; `unset` restores defaults. Edit `rules` in YAML. The default project directory is `~/project`.

```yaml
default:
  gitSite: github.com
  username: ""
  cmdProgram: "" # empty selects the platform default
  idea: ""
storage:
  projectDir: ~/project
rules:
  - idea: webstorm
    file: [package.json]
  - idea: goland
    file: [go.mod]
  - idea: rustrover
    file: [Cargo.toml]
  - idea: pycharm
    file: [pyproject.toml, requirements.txt]
  - idea: studio
    file: [android/build.gradle, build.gradle]
  - idea: idea
    file: [gradlew]
```

IDE selection: `--ide`, then the first matching rule, then `default.idea`.

## :desktop_computer: Desktop platforms

| Platform | IDE | Terminal default | Browser |
| --- | --- | --- | --- |
| macOS | PATH launcher or JetBrains .app | Terminal | `open` |
| Linux | PATH launcher | xdg-terminal-exec or common terminal emulator | `xdg-open` |
| Windows | PATH launcher or JetBrains `64.exe` | PowerShell | `rundll32` |

Set `default.cmdProgram` to a terminal executable, or leave it empty for the platform default. On macOS/Linux, shells such as `zsh` and `bash` cannot create a desktop terminal window by themselves.

Run GUI commands from a desktop session. Use `code pwd` to work in the current shell instead.

## :wastebasket: Pruning

```sh
code prune Mmx233/CodeCli                  # preview only
code prune Mmx233/CodeCli --apply          # actually remove
code prune Mmx233/CodeCli --force          # preview despite local data
code prune Mmx233/CodeCli --force --apply  # knowingly discard protected local data
```

Prune takes explicit repository targets and previews by default. Add `--apply` to delete them.

Local changes, untracked/ignored files, stash, local-only branches/commits and tags are protected. `--force` permits discarding that data, but always retains managed-path, symlink and worktree checks. Inspect the preview before applying it.
