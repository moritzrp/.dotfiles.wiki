## git

```bash
git config --global user.name moritzrp
git config --global user.email 50995474+moritzrp@users.noreply.github.com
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
```

## ripgrep

### windows

```powershell
winget install BurntSushi.ripgrep.MSVC
```

## glazewm

Download latest release from https://github.com/glzr-io/glazewm/releases