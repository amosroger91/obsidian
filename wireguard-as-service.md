---
aliases:
tags:
  - guide
  - kscomputing
  - support
---

If they already have wireguard you'll have to make a new config file for them, so you'll want to remove the one on their computer, as well as from the UDM portal

Then create a new configuration in UDM for the computer, download the file

Copy config file to desktop of device you want to configure

rename the file to "wireguard.conf"

run the following command to set the config properly (changes the 0.0.0.0 subnet to 10.0.0.0/24)

```
powershell -Command "(Get-Content '%USERPROFILE%\Desktop\wireguard.conf') -replace '0\.0\.0\.0', '10.0.0.0/24' | Set-Content '%USERPROFILE%\Desktop\wireguard.conf'"
```

at this point you should have wireguard installed, because the next step will use the CLI which is automatically installed, if you don't have it, download and install it now

then run the following command to install the tunnel as a service:

```
wireguard /installtunnelservice "%USERPROFILE%\Desktop\wireguard.conf"
```

## Related

- [[DNS]]
- [[Domain]]
- [[the-osi-model]]

