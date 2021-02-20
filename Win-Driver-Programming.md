# Driver Sign

## Offline Driver signing
### Set correct time with admin Pri for cert
```
date 01-01-14
```
### Sign with signtool
```
signtool sign /ac ca.cer /f cert.pfx driver.sys
```
### Specify password if pfx file is protected
```
signtool sign /ac ca.cer /f cert.pfx /p <password> driver.sys
```
[Microsoft CA cer files](https://docs.microsoft.com/en-us/windows-hardware/drivers/install/cross-certificates-for-kernel-mode-code-signing)

# Driver Loading
## load and start with sc (admin priv)
### Create Service
```
sc create <driver name> binPath=<driver path> type=kernel
```
### Start Service
```
sc start <driver name>
```

#Sources  
[awesome-windows-kernel-security-development](https://github.com/ExpLife0011/awesome-windows-kernel-security-development)
