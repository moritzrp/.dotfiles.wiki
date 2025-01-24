## general

One thig to keep in mind: `winget` can install a list of packages by just adding more queries to it.

## ssh

TODO: Copy ssh config from repository.

```powershell
mkdir $env:USERPROFILE\.ssh
ssh-keygen -t ed25519 -C "moritzrp@$env:COMPUTERNAME" -f $env:USERPROFILE\.ssh\moritzrp
```

## git

```powershell
winget install --id Git.Git -e --source winget
```

```bash
git config --global user.name moritzrp
git config --global user.email 50995474+moritzrp@users.noreply.github.com
```

## python

```powershell
 winget install -e --id Python.Python.3.13 # UI installer
```

## go

```powershell
Start-BitsTransfer -Source https://go.dev/dl/go1.23.5.windows-amd64.msi -Destination $env:USERPROFILE\Downloads\go_installer.msi
Start-Process $env:USERPROFILE\Downloads\go_installer.msi # UI with user interaction
```

## node

```powershell
winget install Schniz.fnm
```

```powershell
fnm install 22 # required the powershell config to be set already
```

## nvim

```powershell
winget install zig.zig fzf BurntSushi.ripgrep.MSVC # dependencies
winget install Neovim.Neovim
```

As admin 💩 and cmd:
```
mklink /d %userprofile%\AppData\Local\nvim %userprofile%\.dotfiles\config\nvim
```

## alacritty

https://alacritty.org/

Install via installer.

## vscode

```powershell
# UI installer
winget install Microsoft.VisualStudioCode --override '/SILENT /mergetasks="!runcode,addcontextmenufiles,addcontextmenufolders"'
```

## glazewm

```powershell
winget install GlazeWM # UI installer
```

## windows terminal

```powershell
winget install Microsoft.WindowsTerminal # UI installer
```