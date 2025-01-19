## git

```bash
git config --global user.name moritzrp
git config --global user.email 50995474+moritzrp@users.noreply.github.com
```

### windows
```powershell
winget install --id Git.Git -e --source winget
```

## ssh

### windows

```powershell
mkdir $env:USERPROFILE\.ssh
ssh-keygen -t ed25519 -C "moritzrp@$env:COMPUTERNAME" -f $env:USERPROFILE\.ssh\moritzrp
```
## nvim

### windows

```powershell
winget install Neovim.Neovim
# dependencies
winget install zig.zig
winget install fzf
```

As admin 💩 and cmd:
```
mklink /d %userprofile%\AppData\Local\nvim %userprofile%\.dotfiles\config\nvim
```

## ripgrep

### windows

```powershell
winget install BurntSushi.ripgrep.MSVC
```

## glazewm

Download latest release from https://github.com/glzr-io/glazewm/releases