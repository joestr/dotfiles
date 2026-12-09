# dotfiles
My dotfiles

## Debian 13

* Install _Bash_ completions: `apt install bash-completion`
* Install _Git_: `apt install git`
* Install _Vim_: `apt install vim`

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
# Git (Debian 13 specific)
wget -q --show-progress https://raw.githubusercontent.com/joestr/dotfiles/master/git/gitconfig-debian.ini -O $INSTALLPATH/.gitconfig
mkdir -p $INSTALLPATH/.local/share/joestr-dotfiles/git
wget -q --show-progress https://raw.githubusercontent.com/joestr/dotfiles/master/git/gitignore.txt -O $INSTALLPATH/.local/share/joestr-dotfiles/git/gitignore.txt
wget -q --show-progress https://curl.se/ca/cacert-2026-12-03.pem -O $INSTALLPATH/.local/share/joestr-dotfiles/git/cacerts.pem
git config --global core.excludesfile "$INSTALLPATH/.local/share/joestr-dotfiles/git/gitignore.txt"
git config --global http.sslCAInfo "$INSTALLPATH/.local/share/joestr-dotfiles/git/cacerts.pem"
git config --global user.name "Place Holder"
git config --global user.email "placeholder@example.invalid"
git config --global user.signingkey "0123456789ABCDEF"
```

## Windows 11

* Install _Git for Windows_ from [here](https://git-scm.com/install/windows)
* Install _Git LFS_ from [here](https://git-lfs.com/)
* Install _PowerShell 7_ from [here](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows?view=powershell-7.7).
* Install _posh-git_: `Install-Module -Name "posh-git"`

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
# Git (Windows 11 specific)
Invoke-WebRequest -Method Get `
 -Uri "https://raw.githubusercontent.com/joestr/dotfiles/master/git/gitconfig-windows.ini" `
 -OutFile "${env:USERPROFILE}\.gitconfig"
New-Item -ItemType Directory -Path "${env:APPDATA}\Joel-Dotfiles\Git\" -ErrorAction Ignore
Invoke-WebRequest -Method Get `
 -Uri "https://raw.githubusercontent.com/joestr/dotfiles/master/git/gitignore.txt" `
 -OutFile "${env:APPDATA}\Joel-Dotfiles\Git\gitignore.txt"
Invoke-WebRequest -Method Get `
 -Uri "https://curl.se/ca/cacert-2026-12-03.pem" `
 -OutFile "${env:APPDATA}\Joel-Dotfiles\Git\cacerts.pem"
$gitcoreexcludesfile="${env:APPDATA}\Joel-Dotfiles\Git\gitignore.txt".Replace("\", "\\")
git config --global core.excludesfile "$gitcoreexcludesfile"
$githttpsslcainfo="${env:APPDATA}\Joel-Dotfiles\Git\cacerts.pem".Replace("\", "\\")
git config --global http.sslCAInfo "$githttpsslcainfo"
git config --global user.name "Place Holder"
git config --global user.email "placeholder@example.invalid"
git config --global user.signingkey "0123456789ABCDEF"
# SciTE
Invoke-WebRequest -Method Get `
 -Uri "https://raw.githubusercontent.com/joestr/dotfiles/master/scite/SciTEUser.properties" `
 -OutFile "${env:USERPROFILE}\SciTEUser.properties"
```
