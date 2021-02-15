# Driver Sign

## Offline Driver signing
### Set correct time with admin Pri for cert and Sign with signtool
```
date 01-01-14
signtool sign /ac ca.cer /f cert.pfx driver.sys
```