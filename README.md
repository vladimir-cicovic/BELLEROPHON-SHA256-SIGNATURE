# BELLEROPHON-SHA256-SIGNATURE

<!-- status:start -->
![Setup verified](.github/badges/setup-ok.svg)

**Last check: 2026-12-19 19:49 UTC** ([run](https://github.com/vladimir-cicovic/BELLEROPHON-SHA256-SIGNATURE/actions/runs/50531924311)). `setup-bellerophone-0.9.2.exe` on the download server matches the signed `SHA256SUMS`, and the download page and the [DNS TXT record](https://dns.google/query?name=sha256-0-9-2.bellerophon.vladimircicovic.com&rr_type=TXT) show the same SHA-256.
<!-- status:end -->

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

Or open the same record in the browser through Google Public DNS: [sha256-0-9-2.bellerophon.vladimircicovic.com](https://dns.google/query?name=sha256-0-9-2.bellerophon.vladimircicovic.com&rr_type=TXT). The hash is in the `data` field of the answer.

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

A GitHub Actions workflow ([check-sha256.yml](.github/workflows/check-sha256.yml)) runs every 8 hours. It downloads every setup listed in `SHA256SUMS` from the download server and checks that:

- the SHA-256 of the file on the server matches `SHA256SUMS`,
- `SHA256SUMS.asc` is a good signature from key `6AF42799ED46A824626E9961C92A90E68B523DE3`,
- `SHA256SUMS`, `SHA256SUMS.asc` and the public key on the server are identical to this repository,
- the download page shows the same SHA-256,
- the DNS TXT record (read through Google and Cloudflare DNS) has the same SHA-256.

Each run writes its result into the status block at the top of this page, with the time of the check.

What the badge means:

- ![Setup verified](.github/badges/setup-ok.svg) **green**: at the last check every copy matched. The file on the server is the one that was signed. It is still worth checking the SHA-256 of your own download, as described above.
- ![Do not install](.github/badges/setup-fail.svg) **red**: something did not match. Do not download or run the setup until the badge is green again. The list under the badge says what did not match. A red badge can also mean the server was briefly unreachable; the next run clears it if so.

When the check fails, an issue labelled `integrity` is also opened in this repository.

If the "Last check" time is more than a day old, the automatic check has stopped: do not rely on an old green badge.
