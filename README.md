# PolluxDEX Wallet: published releases

The PolluxDEX Wallet runs as one web page, **https://wallet.polluxdex.com/**. Your phone key lives encrypted on your
device; the page has no internet permission. You still trust whoever serves that page, as with any website wallet.
This repository lets anyone check that the page being served is a published release, not a modified one.

## Current version

| Version | Fingerprint (sha256) | Live since |
|---|---|---|
| **0.2.28** | `62321712d36e65395ae4ea7a3c6207ab374a4681c6ab43ab4a4a4cdd3c300d5e` | 2026-12-25 |

The wallet shows its version at the bottom of its screen ("v0.2.28"). 0.2.26 and 0.2.27 are replaced but still
listed in `SHA256SUMS`; **0.2.10 to 0.2.25** are historical/retired and no longer in it. Older versions: [RELEASES.md](RELEASES.md).

## What's in this repository
- `SHA256SUMS`: the fingerprints of the versions that are **allowed right now** (normally just the newest).
- `releases/<fingerprint>/release.json`: the exact security headers that version must be served with.
- `RELEASES.md`: the full history.
- `watch/`: the watcher PolluxDEX runs on a separate server (alerts to Discord). You can run it too.

## Check it yourself (any computer with curl)

```
curl -s https://wallet.polluxdex.com/ | sha256sum
curl -s https://raw.githubusercontent.com/pollux254/polluxdex-wallet-releases/main/SHA256SUMS
```
The first fingerprint must appear in the second list. If it doesn't, **don't sign anything with the PolluxDEX Wallet**
and tell PolluxDEX. Your MASTER paper can always remove the phone key and take the wallet back.

## Run the watcher yourself
`watch/polluxdex-wallet-watch` is a small bash script (curl + sha256sum + python3 for the alert). Set
`ALLOW_URL=https://raw.githubusercontent.com/pollux254/polluxdex-wallet-releases/main/SHA256SUMS` and
`DISCORD_WEBHOOK_URL=...` (your own) and run it every few minutes. Besides the fingerprint, it compares every security
header the page is served with against that version's `releases/<fingerprint>/release.json` (a weakened CSP,
`frame-ancestors`, `X-Frame-Options` or Permissions-Policy is an alert). Keep its env file root-owned, mode 600 (it is
read as shell code). A local allow file is added to the published list, so keep it to the live fingerprint only, or empty.

## Release steps (every version, in this order)
1. **Allow:** a PR adds the new fingerprint to `SHA256SUMS`, `releases/<first 16>/release.json` and `RELEASES.md`
   ("allowed, not yet live"). Only the owner merges it, after checking the fingerprint against the build.
2. **Deploy** the wallet page, and check `curl -s https://wallet.polluxdex.com/ | sha256sum` shows the new fingerprint.
3. **Retire (don't skip):** a second PR leaves only the new fingerprint in `SHA256SUMS`, marks the old ones
   "historical/retired" in `RELEASES.md`, updates "Current version" above, and the local allow file on each watcher
   server is set to the new fingerprint. Every old fingerprint left allowed is a version that could be served again
   without an alert.
