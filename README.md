# BELLEROPHON-SHA256-SIGNATURE

| Version | File | SHA256 |
|---|---|---|
| 0.9.2 | [setup-bellerophone-0.9.2.exe](https://www.vladimircicovic.com/bellerophone/setup-bellerophone-0.9.2.exe) | `0350fd1c3a8a9d2b666fa9b59c55455d307875c42623e5fe069a1bf3b9432313` |

## How to verify

The same hash is published in three separate places: this repository, the download page and a DNS TXT record. All three must match the hash of the file you downloaded.

Hash of the downloaded file (PowerShell):

```powershell
Get-FileHash .\setup-bellerophone-0.9.2.exe -Algorithm SHA256
```

DNS TXT record:

```powershell
Resolve-DnsName -Type TXT sha256-0-9-2.bellerophon.vladimircicovic.com
```

Download page: https://www.vladimircicovic.com/bellerophone/
