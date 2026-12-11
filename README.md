# mac-first-steps

My personal checklist for setting up a new MacBook as a cloud and DevOps workstation:
package management, terminal, shell and core developer tools, in the order I install them.

## Setup flow

```mermaid
flowchart LR
    H[Homebrew] --> T["iTerm2"]
    T --> Z["Oh My Zsh<br/>+ zsh-autosuggestions"]
    Z --> P["Powerlevel10k theme"]
    H --> D["VS Code · Git · GitHub Desktop · Docker Desktop"]
```

## Steps

| Step | Command |
|---|---|
| Package manager | Install [Homebrew](https://brew.sh/) |
| Terminal | `brew install --cask iterm2` |
| Editor | `brew install --cask visual-studio-code` |
| Source control | `brew install git` and `brew install --cask github` |
| Containers | `brew install --cask docker` (Docker Desktop, with optional built-in Kubernetes) |
| Shell framework | [Oh My Zsh](https://ohmyz.sh/) |
| Shell plugins | `zsh-autosuggestions` into `$ZSH_CUSTOM/plugins` |
| Prompt theme | [Powerlevel10k](https://github.com/romkatv/powerlevel10k) into `$ZSH_CUSTOM/themes` |

Full notes with every command: [First things first](First%20things%20first).
Terminal styling references: [iterm2 setup](iterm2%20setup) (credit: Engineering with Utsav).

> Tip: piping install scripts from the internet into a shell runs them with your privileges.
> Download and read the script first, or install from a package manager where one exists.
