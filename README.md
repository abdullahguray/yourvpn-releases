# YourVPN releases

Official installers for **YourVPN**, a lightweight Windows 10/11 (x64) client
for the [VPN Gate](https://www.vpngate.net/) public relay network.

Download `YourVPN-Setup.exe` from the [latest release](../../releases/latest).
It is a single offline installer: the OpenVPN engine, the Microsoft-signed
TAP-Windows6 driver and all other components are included.

## Files in every release

| File | Purpose |
|---|---|
| `YourVPN-Setup.exe` | Installer (administrator rights are needed only to install) |
| `update.json` | Update manifest read by installed copies of YourVPN |
| `update.json.sig` | ECDSA P-256 signature of `update.json` |
| `openvpn-2.7.9.tar.gz`, `tap-windows6-9.27.0.zip` | Corresponding source code of the bundled GPL components |

Installed copies only accept an update when `update.json.sig` verifies with
the public key built into the app and the installer matches the SHA-256 in
`update.json`. Public key (base64 CNG ECDSA P-256 blob):

```
RUNTMSAAAAAIzmECCGJah7vTX1FatO9iDEOQMAOzpt5g2Cvj34MFfbUj/yCiV4N5FXzHz3CJO6wMx9uhpWVrdaJXIwTJEp6o
```

## Privacy

VPN Gate relays are run by volunteers. VPN Gate states that it keeps
connection logs for at least three months and that relays record packet
headers. A VPN does not make you anonymous. See
https://www.vpngate.net/en/about_abuse.aspx.
