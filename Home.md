# Welcome to the secman wiki! 😎

* If you don't have secman installed, see this 👇

## What's secman 🤨

## Linux/WSL

- [**Curl**](#curl)
- [**Brew**](#homebrew)
- [**Apt**](#apt)
- [**Rpm**](#rpm)

### Curl

`curl -fsSL https://raw.githubusercontent.com/abdfnx/secman/HEAD/tools/install_linux.sh | bash`

### Homebrew

`brew tap secman-team/smx && brew install secman`

### Apt

download **secman_latest_version_x64.deb**, then
`sudo apt install ./secman_latest_version_x64.deb`

### Rpm

download **secman_latest_version_x64.rpm**, then
`sudo rpm -ivh install ./secman_latest_version_x64.rpm --nodeps`

## MacOS

- [**Curl**](#curl-1)
- [**Brew**](#homebrew-1)

### Curl

`curl -fsSL https://raw.githubusercontent.com/abdfnx/secman/HEAD/tools/install_osx.sh | bash`

### Homebrew

`brew tap secman-team/smx && brew install secman`

## Windows

- by [**Invoke-Expression**](#invoke-expression)
- by [**Scoop**](#scoop)
- by [**MSI Installer**](#msi-installer)

### Invoke-Expression

Make sure [PowerShell 5](https://aka.ms/wmf5download) (or later, include [PowerShell Core](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-windows?view=powershell-6)) and [.NET Framework 4.5](https://www.microsoft.com/net/download) (or later) are installed.

```pwsh
iwr -useb https://raw.githubusercontent.com/secman-team/install/HEAD/win/install.ps1 | iex
```

### Scoop

```pwsh
scoop install secman
```

### MSI Installer

> MSI installer is available for download on the [releases](https://github.com/secman-team/secman/releases/latest).

## Build from source

see [docs/from_source.md](https://github.com/secman-team/secman/blob/main/docs/from_source.md)