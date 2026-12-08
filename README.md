# dotfiles
My dotfiles

## Debian

`apt install bash-completion`

### Bash
```bash
INSTALLPATH="$HOME"
#INSTALLPATH="/etc/skel"
wget -q --show-progress https://raw.githubusercontent.com/joestr/dotfiles/master/bash/.bashrc -O $INSTALLPATH/.bashrc
wget -q --show-progress https://raw.githubusercontent.com/joestr/dotfiles/master/bash/.bash_login -O $INSTALLPATH/.bash_login
wget -q --show-progress https://raw.githubusercontent.com/joestr/dotfiles/master/bash/.bash_aliases -O $INSTALLPATH/.bash_aliases
wget -q --show-progress https://raw.githubusercontent.com/joestr/dotfiles/master/bash/.bash_logout -O $INSTALLPATH/.bash_logout
mkdir -p $INSTALLPATH/.local/share/joestr-dotfiles
wget -q --show-progress https://raw.githubusercontent.com/joestr/dotfiles/master/bash/joel.bash -O $INSTALLPATH/.local/share/joestr-dotfiles/joel.bash
# Vim
wget -q --show-progress https://raw.githubusercontent.com/joestr/dotfiles/master/vim/.vimrc -O $INSTALLPATH/.vimrc
# Nano
wget -q --show-progress https://raw.githubusercontent.com/joestr/dotfiles/master/nano/.nanorc -O $INSTALLPATH/.nanorc
# Codewhale
mkdir -p $INSTALLPATH/.codewhale
wget -q --show-progress https://raw.githubusercontent.com/joestr/dotfiles/master/codewhale/config.toml -O $INSTALLPATH/.codewhale/config.toml
```

## Windows 11

* Install PowerShell 7 from [here](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows?view=powershell-7.5).
* `Install-Module -Name "posh-git"`

### PowerShell 7

```powershell
New-Item -ItemType Directory -Path "${env:USERPROFILE}\Documents\PowerShell\" -ErrorAction Ignore
Invoke-WebRequest -Method Get `
 -Uri "https://raw.githubusercontent.com/joestr/dotfiles/master/powershell/Microsoft.PowerShell_profile.ps1" `
 -OutFile "${env:USERPROFILE}\Documents\PowerShell\Microsoft.PowerShell_profile.ps1"
# Vim
Invoke-WebRequest -Method Get `
 -Uri "https://raw.githubusercontent.com/joestr/dotfiles/master/vim/.vimrc" `
 -OutFile "${env:USERPROFILE}\.vimrc"
# Codewhale
New-Item -Type Directory -Path "${env:USERPROFILE}\.codewhale"
Invoke-WebRequest -Method Get `
 -Uri "https://raw.githubusercontent.com/joestr/dotfiles/master/codewhale/config.toml" `
 -OutFile "${env:USERPROFILE}\.codewhale\config.toml"
```
