## ssh

### Windows

```powershell
mkdir $env:USERPROFILE\.ssh
ssh-keygen -t ed25519 -C "moritzrp@$env:COMPUTERNAME" -f $env:USERPROFILE\.ssh\moritzrp
```
## nvim

### Windows

```powershell
winget install Neovim.Neovim
```

## ripgrep

### Windows

```powershell
winget install BurntSushi.ripgrep.MSVC
```

## glazewm

Download latest release from https://github.com/glzr-io/glazewm/releases