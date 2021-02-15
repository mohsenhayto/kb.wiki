# Driver Sign

## Offline Driver signing
### Set correct time with admin Pri for cert
```
date 01-01-14
```
### Sign with signtool
```
signtool sign /f cert.pfx driver.sys
```
### Specify password if pfx file is protected
```
signtool sign /f cert.pfx /p <password> driver.sys
```