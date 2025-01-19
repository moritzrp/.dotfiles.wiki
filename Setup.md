## common

One thig to keep in mind: `winget` can install a list of packages by just adding more queries to it.

### git

```bash
git config --global user.name moritzrp
git config --global user.email 50995474+moritzrp@users.noreply.github.com
```

#### windows
```powershell
winget install --id Git.Git -e --source winget
```

### ssh

#### windows

```powershell
mkdir $env:USERPROFILE\.ssh
ssh-keygen -t ed25519 -C "moritzrp@$env:COMPUTERNAME" -f $env:USERPROFILE\.ssh\moritzrp
```
### nvim

#### windows

```powershell
winget install Neovim.Neovim
# dependencies
winget install zig.zig
winget install fzf
winget install BurntSushi.ripgrep.MSVC
```

As admin 💩 and cmd:
```
mklink /d %userprofile%\AppData\Local\nvim %userprofile%\.dotfiles\config\nvim
```

### vscode

#### windows

```powershell
winget install Microsoft.VisualStudioCode --override '/SILENT /mergetasks="!runcode,addcontextmenufiles,addcontextmenufolders"'
```

### python

#### windows

```powershell
 winget install -e --id Python.Python.3.13
```

## windows only

### glazewm

```powershell
winget install GlazeWM
```

### windows terminal

```powershell
winget install Microsoft.WindowsTerminal
```