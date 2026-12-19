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

## Release signing key (OpenPGP)

```
Vladimir Cicovic (Bellerophon release signing) <vladimir@vladimircicovic.com>
ed25519, fingerprint:
6AF4 2799 ED46 A824 626E  9961 C92A 90E6 8B52 3DE3
```

The public key is in this repository ([bellerophon-release-public.asc](bellerophon-release-public.asc)) and on keys.openpgp.org. The fingerprint is also on the download page. Compare it before you trust a signature.

Import the key:

```powershell
gpg --keyserver hkps://keys.openpgp.org --recv-keys 6AF42799ED46A824626E9961C92A90E68B523DE3
# or
gpg --import bellerophon-release-public.asc
```

Version 0.9.2 is signed: [SHA256SUMS](SHA256SUMS) and [SHA256SUMS.asc](SHA256SUMS.asc) are in this repository and on the download page. Verify them with:

```powershell
gpg --verify SHA256SUMS.asc SHA256SUMS
```

The output must say `Good signature` and show the fingerprint above.

## Automatic check

A GitHub Actions workflow ([check-sha256.yml](.github/workflows/check-sha256.yml)) runs every 4 hours. It downloads every setup listed in `SHA256SUMS` from the download server and checks that:

- the SHA-256 of the file on the server matches `SHA256SUMS`,
- `SHA256SUMS.asc` is a good signature from key `6AF42799ED46A824626E9961C92A90E68B523DE3`,
- `SHA256SUMS`, `SHA256SUMS.asc` and the public key on the server are identical to this repository,
- the download page shows the same SHA-256,
- the DNS TXT record (read through Google and Cloudflare DNS) has the same SHA-256.

If anything differs, the run fails and an issue labelled `integrity` is opened in this repository.

[![Check published setup](https://github.com/vladimir-cicovic/BELLEROPHON-SHA256-SIGNATURE/actions/workflows/check-sha256.yml/badge.svg)](https://github.com/vladimir-cicovic/BELLEROPHON-SHA256-SIGNATURE/actions/workflows/check-sha256.yml)
