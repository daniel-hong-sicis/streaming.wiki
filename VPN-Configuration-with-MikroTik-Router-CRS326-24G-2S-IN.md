## Login
Run WinBox application (Windows) and press connect button.

<img width="494" alt="winbox64_q2bHnI9xri" src="https://user-images.githubusercontent.com/89110615/135215609-8db9b644-4b7d-4180-8cf5-06543a9d6191.png">


And click "Quick Set" Left Menu

<img width="556" alt="winbox64_GN6nsV4ZDT" src="https://user-images.githubusercontent.com/89110615/135216631-92d2a1e2-fdd6-4655-b127-78de6329f35b.png">

And choose "Router" of the Configuration > Mode 
And choose Automatic on the "Address Acqusition" Menu
This will determine WAN ip and gateway address from the ISP Router. 

## Initial IP Config
```
Eth1's Local Network
  IP Address: 10.0.0.1
  Net Mask: 255.255.255.0 (/24)
  Check DHCP Server
  DHCP Server range: 10.0.0.100~10.0.0.254
  Check NAT "on"
```

## VPN Config
### Add L2TP Server
<img width="556" alt="winbox64_MglASlBMmU" src="https://user-images.githubusercontent.com/89110615/135217941-917c7b39-d4fe-479d-84a3-b515bbf356c5.png">

```
Check "Enabled" checkbox
Select "de
```

## VPN Config
```
Local Address 10.0.10.1
Remote Address 10.0.10.2
```
<img width="556" alt="winbox64_9rfEk6dlAC" src="https://user-images.githubusercontent.com/89110615/135217438-5461e762-30af-426c-9299-be88f5f887f4.png">