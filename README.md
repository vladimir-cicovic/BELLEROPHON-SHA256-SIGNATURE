# BELLEROPHON-SHA256-SIGNATURE

<!-- status:start -->
![Setup verified](.github/badges/setup-ok.svg)

**Last check: 2026-12-25 05:53 UTC** ([run](https://github.com/vladimir-cicovic/BELLEROPHON-SHA256-SIGNATURE/actions/runs/51735140745)). `setup-bellerophone-0.9.3.exe`, `bellerophon_0.9.3_amd64.deb`, `setup-bellerophone-0.9.2.exe` on the download server match the signed SHA-256 lists, and the download page and the [DNS TXT records](#dns-check) show the same SHA-256.
<!-- status:end -->

| Version | Platform | File | SHA256 |
|---|---|---|---|
| 0.9.3 | Windows 10 / 11 | [setup-bellerophone-0.9.3.exe](https://www.vladimircicovic.com/bellerophone/setup-bellerophone-0.9.3.exe) | `7002ba27ad52c9a5e7e5320b9dc04b61a10f56cba02c889d10b27357770e84fa` |
| 0.9.3 | Ubuntu 24.04+ (amd64) | [bellerophon_0.9.3_amd64.deb](https://www.vladimircicovic.com/bellerophone/bellerophon_0.9.3_amd64.deb) | `30d6dedfb7f9c60f71c06ee671a93b2801b6ea2374b25f83d1d95d04fb0d409c` |
| 0.9.2 | Windows 10 / 11 | [setup-bellerophone-0.9.2.exe](https://www.vladimircicovic.com/bellerophone/setup-bellerophone-0.9.2.exe) | `0350fd1c3a8a9d2b666fa9b59c55455d307875c42623e5fe069a1bf3b9432313` |

The newest version is 0.9.3. Older versions stay on the download server and in this table; their signed lists are in [releases/](releases/).

## DNS check

Each file also has its SHA-256 in a DNS TXT record. The value must be the same as in the table above.

| Version | File | DNS TXT record |
|---|---|---|
| 0.9.3 | `setup-bellerophone-0.9.3.exe` | [sha256-0-9-3.bellerophon.vladimircicovic.com](https://dns.google/query?name=sha256-0-9-3.bellerophon.vladimircicovic.com&rr_type=TXT) |
| 0.9.3 | `bellerophon_0.9.3_amd64.deb` | [sha256-0-9-3.bellerophon-linux.vladimircicovic.com](https://dns.google/query?name=sha256-0-9-3.bellerophon-linux.vladimircicovic.com&rr_type=TXT) |
| 0.9.2 | `setup-bellerophone-0.9.2.exe` | [sha256-0-9-2.bellerophon.vladimircicovic.com](https://dns.google/query?name=sha256-0-9-2.bellerophon.vladimircicovic.com&rr_type=TXT) |

The links open the record through Google Public DNS; the hash is in the `data` field of the answer. From a terminal:

```powershell
Resolve-DnsName -Type TXT sha256-0-9-3.bellerophon.vladimircicovic.com
```

```bash
dig +short TXT sha256-0-9-3.bellerophon-linux.vladimircicovic.com
```

## How to verify

The same hash is published in three separate places: this repository, the download page and a DNS TXT record. All three must match the hash of the file you downloaded.

### Windows

Hash of the downloaded file (PowerShell):

```powershell
Get-FileHash .\setup-bellerophone-0.9.3.exe -Algorithm SHA256
```

DNS TXT record: see [DNS check](#dns-check).

Signed list: [SHA256SUMS](SHA256SUMS) and [SHA256SUMS.asc](SHA256SUMS.asc).

```powershell
gpg --verify SHA256SUMS.asc SHA256SUMS
```

### Linux (Ubuntu 24.04 and newer)

Tested on Ubuntu 24.04 LTS and 26.04 LTS. Hash of the downloaded file:

```bash
sha256sum bellerophon_0.9.3_amd64.deb
```

DNS TXT record: see [DNS check](#dns-check).

Signed list and the package's own signature: [sha256-0-9-3.bellerophon-linux](sha256-0-9-3.bellerophon-linux), [sha256-0-9-3.bellerophon-linux.asc](sha256-0-9-3.bellerophon-linux.asc), [bellerophon_0.9.3_amd64.deb.asc](bellerophon_0.9.3_amd64.deb.asc). The .deb also carries a debsigs signature (`_gpgorigin`) made with the same key.

```bash
gpg --verify sha256-0-9-3.bellerophon-linux.asc sha256-0-9-3.bellerophon-linux
sha256sum -c sha256-0-9-3.bellerophon-linux
gpg --verify bellerophon_0.9.3_amd64.deb.asc bellerophon_0.9.3_amd64.deb
sudo apt install ./bellerophon_0.9.3_amd64.deb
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

```bash
gpg --keyserver hkps://keys.openpgp.org --recv-keys 6AF42799ED46A824626E9961C92A90E68B523DE3
# or
gpg --import bellerophon-release-public.asc
```

Every signature must say `Good signature` and show the fingerprint above.

## Automatic check

A GitHub Actions workflow ([check-sha256.yml](.github/workflows/check-sha256.yml)) runs every 8 hours. It downloads every file listed in the signed lists from the download server (the current Windows setup, the current Linux package and the older setups in `releases/`) and checks that:

- the SHA-256 of each file on the server matches its signed list,
- every list is a good signature from key `6AF42799ED46A824626E9961C92A90E68B523DE3`,
- the lists, their signatures, the .deb signature and the public key on the server are identical to this repository,
- the download page shows the SHA-256 of the current Windows setup and the current Linux package,
- the DNS TXT record of each file (read through Google and Cloudflare DNS) has the same SHA-256.

Each run writes its result into the status block at the top of this page, with the time of the check.

What the badge means:

- ![Setup verified](.github/badges/setup-ok.svg) **green**: at the last check every copy matched. The files on the server are the ones that were signed. It is still worth checking the SHA-256 of your own download, as described above.
- ![Do not install](.github/badges/setup-fail.svg) **red**: something did not match. Do not download or install until the badge is green again. The list under the badge says what did not match. A red badge can also mean the server was briefly unreachable; the next run clears it if so.

When the check fails, an issue labelled `integrity` is also opened in this repository.

If the "Last check" time is more than a day old, the automatic check has stopped: do not rely on an old green badge.
