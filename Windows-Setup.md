## general

One thig to keep in mind: `winget` can install a list of packages by just adding more queries to it.

## git

```bash
git config --global user.name moritzrp
git config --global user.email 50995474+moritzrp@users.noreply.github.com
```

```powershell
winget install --id Git.Git -e --source winget
```

## ssh

```powershell
mkdir $env:USERPROFILE\.ssh
ssh-keygen -t ed25519 -C "moritzrp@$env:COMPUTERNAME" -f $env:USERPROFILE\.ssh\moritzrp
```
## nvim

```powershell
winget install Neovim.Neovim
# dependencies
winget install zig.zig fzf BurntSushi.ripgrep.MSVC
```

As admin 💩 and cmd:
```
mklink /d %userprofile%\AppData\Local\nvim %userprofile%\.dotfiles\config\nvim
```

## vscode

Has UI installer.

```powershell
winget install Microsoft.VisualStudioCode --override '/SILENT /mergetasks="!runcode,addcontextmenufiles,addcontextmenufolders"'
```

## python

Has UI installer.

```powershell
 winget install -e --id Python.Python.3.13
```

## glazewm

Has UI installer.

```powershell
winget install GlazeWM
```

## windows terminal

Has UI installer.

```powershell
winget install Microsoft.WindowsTerminal
```