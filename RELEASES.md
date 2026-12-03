# Release history (newest first)

| Version | Fingerprint (sha256 of wallet.html) | Published | Allowed now |
|---|---|---|---|
| **0.2.14** | `3114672a841c9d5c788db405c405703cc098674a441419918b8ae8fcd5426394` | 2026-12-03 | yes (allowed, not yet live; no lockouts from site bugs: a request check declines with "Not signed. Nothing was locked." and old locks lift (with a one-time notice); a send to another address is no longer refused: it shows the full address in groups of 4, says when the address is new, and signs only after your own tap + Face ID, never by a PIN session alone. Key changes, account flags and AccountDelete stay refused. Includes 0.2.13 (never deployed). Reviewed by Grok Bot) |
| 0.2.12 | `56121d475a4390ecd875ed606b3b7faa2170fe22f59e8c66fe565b19f362c162` | 2026-12-02 | yes (still live until 0.2.14 is deployed; live since 2026-12-02; copy the wallet to another browser with a transfer code: a fresh sealed copy, opened only with the same Face ID passkey and the PIN, expires in 10 minutes, wrong PINs limited, never from a locked wallet. Reviewed by Grok Bot. Signing rules unchanged) |
| 0.2.11 | `8d112f8b9038a41e3addcdb9729497a21f805988092e75ea7bda8a7c01e9a68e` | 2026-12-02 | yes (allowed, not yet live; says plainly the wallet lives in one browser (its own storage; Face ID unlocks it there; other browsers and in-app browsers can't see it), on setup and home screens. Signing rules unchanged) |
| 0.2.10 | `989257796357e63553003aa767a14bb41cab3e7e6745d05fc0f6afaec000a637` | 2026-12-02 | yes (still live until 0.2.11 is deployed; live since 2026-12-02; the risk lock follows the wallet: a wallet set up in a browser after a lock is not held behind it (the same wallet stays locked); signing rules unchanged) |
| 0.2.9 | `6c583e0272a963cf0e348d5e846c6283cec9bb1e5219bb96a3cd2dbe3d1188a5` | 2026-12-02 | no (historical/retired; replaced 2026-12-02 by v0.2.10; shows the wallet fingerprint and how to check it on polluxdex.com/wallet-check and polluxscafe.com/wallet-check before any key is typed. Signing rules unchanged from 0.2.7) |
| 0.2.8 | `dcadc997654c05a20f15bbb38ccb5f054bf2e1707c8202fc1fa78749d124241e` | 2026-12-02 | no (historical/retired; replaced 2026-12-02 by v0.2.10; phone key linking: an Open link-phone-key button with both addresses filled in; Remove from this device works in any browser (two taps instead of a pop-up). Signing rules unchanged from 0.2.7) |
| 0.2.7 | `c9064fefbd231c1d3b9814098d637b144ef66755f592945e8c34f881f8fca08f` | 2026-12-01 | no (historical/retired; replaced 2026-12-02 by v0.2.10; one wallet for polluxdex.com, polluxscafe.com and polluxsocial.com, each with its own rules: Cafe NFT actions explained from ledger facts signed by the Cafe's key `ED19C773…84F8D9`, Social posts only as 1-drop memos to hub `rDJwtPEzcLZ3SsXn6P8te2h28hKJqR22kX`) |
| 0.2.6 | `055a3cd3b8c2cf4c68959ad951ce9dfcb0528306185f1841b999a430d41c73d5` | 2026-11-30 | no (historical/retired; replaced 2026-12-01 by v0.2.7; basket runs: the wallet window stays open between steps ("Signed N of M") so each next approval comes up by itself; every step still its own request + Face ID) |
| 0.2.5 | `2c34c50914079cff64f4a444c342b6ef5cc84a87be992223f4700c3c9f89a57d` | 2026-11-27 | no (historical/retired; replaced 2026-11-30 by v0.2.6; audit H1–H4 / L1 / L3 / M2 / M3: kill switch, no MASTER on the wallet page, approved-list pin, automatic risk checks, Send screen, 15-minute phone pairing, careful warnings) |
| 0.1.9 | `1011f80640dee89eec7d2fade385a63f1403c6a97d6f504a0f5125196c2cde63` | 2026-11-26 | no (historical/retired; replaced 2026-11-27 by v0.2.5) |
| 0.1.8 | `d045d22dd9febe7aa1b1897de82096d9006cd24a91576939c10f39023bc08bf3` | 2026-11-26 | no (wording fixes; replaced 2026-11-26 by v0.1.9) |
| 0.1.7 | `909eb144813da7a166486f43c44424eea4c4702f0be184280b23c4e32bbfa81e` | 2026-11-26 | no (ledger check on the first screen + close old emergency tickets; replaced 2026-11-26 by v0.1.8) |
| 0.1.6 | `2e0fc931d0f65827e58d7feb3f9ce8c61869c8c3f5c594609da2b31f7fbecb9d` | 2026-11-26 | no (simple swap card; replaced 2026-11-26 by v0.1.7) |
| 0.1.5 | `2d7b1e1f949d3c66572921c4ec46eaf0cc4928237c7ed64259d88f96ea463e69` | 2026-11-26 | no (one approval for trust line + swap; replaced 2026-11-26 by v0.1.6) |
| 0.1.4 | `17ee60b19fb336fcaf4355502391c4ebeb31584a56f8519fc90cc477025ff6f5` | 2026-11-26 | no (Face ID prompt by itself; replaced 2026-11-26 by v0.1.5) |
| 0.1.3 | `7744726951e914578df61c18e10fe7cb6c66ecb5b43813bb1f21b06ed712d76e` | 2026-11-25 | no (one screen per swap; replaced 2026-11-26 by v0.1.4) |
| 0.1.2 | `8ed2ea03fa82f7eb37995f93ca6d742ccc18b54d6ec003a7c2582e74d686efb8` | 2026-11-25 | no (v0.1.2: pinned updates; replaced 2026-11-25 by v0.1.3) |
| 0.1.1 | `6a2c68f3270435330dcb741a4a61ca8e5ff047a9b7b03ae8d9104d4a09cc6235` | 2026-11-25 | no (v0.1.1: never deployed; replaced by v0.1.2, which includes it) |
| 0.1.0 | `90ebf35d9459caa0b0a542741b5d8d9fdb68148ecea8f6a05e30a7dd37ab8a07` | 2026-11-25 | no (v0.1.0; replaced 2026-11-25 by v0.1.2) |
| 0.1.0 (test build) | `66847d1966e2f19aae951faf16fb4af00f0d309773a427733cbc7987854b57ba` | 2026-11-25 | no (replaced 2026-11-25; the wallet moved to Cloudflare Pages) |
| 0.1.0 (test build) | `1e4c60e02e8c32884e30043f661752f12e179f56d926a0757915a8b212a8c211` | 2026-11-24 | no (replaced) |
| 0.1.0 (test build) | `b3681da1aad0dba3171e63b4d23412963f8b4d53b511d119bdbbb6517427f760` | 2026-11-24 | no (replaced) |
| 0.1.0 (test build) | `dad7fc24d782f65b0fb739bfc2544f22ca3449f2197d351766edec84a3fbc4bb` | 2026-11-24 | no (replaced) |
| 0.1.0 (test build) | `4190d0849a47b86ee7d244de6826990bf3ecc727982373189d59ca55e23a6127` | 2026-11-24 | no (replaced) |
| 0.1.0 (test build) | `8aa3bdc8a0aadacca00194b2c814c2410fa85e44c55573e455bd2be10615506b` | 2026-11-24 | no (replaced) |
| 0.1.0 (test build) | `9f81ade77cda45045ee4d4d15f0c0fee80819532cf97d8cfbea906b1ec3ffcd7` | 2026-11-24 | no (replaced) |
