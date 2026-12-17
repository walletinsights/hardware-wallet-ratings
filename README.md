# WalletInsights hardware wallet data

Open data behind [WalletInsights](https://walletinsights.io): ratings of
hardware wallets computed with a published formula, the specifications they
are computed from, and a tracker of hardware wallet security incidents.

- **Ratings and specs** — 41 models, one row per model: overall rating
  (0–100), five category scores, value score, secure element, open-source
  scope, connectivity, recovery options, supported networks.
- **Security incidents** — 75 incidents: date, affected models, type,
  severity, attack vector, fix status, who disclosed it, reported losses,
  vendor statement and sources.
- **Formula** — [METHODOLOGY.md](METHODOLOGY.md) lists every factor and its
  points. The same formula produces every number in `data/`.

Licence: [CC BY 4.0](LICENSE). Archived on Zenodo:
[doi:10.5281/zenodo.24104206](https://doi.org/10.5281/zenodo.24104206)
(the DOI always resolves to the latest version).

## Files

| File | Contents |
|---|---|
| `data/wallets.csv`, `data/wallets.json` | Ratings and specifications. The JSON adds field descriptions and metadata. |
| `data/security-incidents.csv`, `data/security-incidents.json` | Security incident tracker. |
| `METHODOLOGY.md` | The rating formula, factor by factor. |
| `scripts/update.py` | Refreshes the snapshot from walletinsights.io and regenerates the table below. Standard library only. |
| `scripts/build_sheet.py` | Builds the manufacturer data sheet (`templates/wallet-data.xlsx`), blank or pre-filled for one model. Needs openpyxl. |
| `scripts/zenodo.py` | Archives a new Zenodo version when incidents change, 5+ overall ratings change, or anything changed and the last version is 30+ days old. |

The live versions are always at `https://walletinsights.io/data/<file>`;
this repository is refreshed weekly and keeps the history of every change
in git.

## Ratings

<!-- ratings:start -->
_Snapshot of 2026-12-14; discontinued models are in the data files but not in this table._

| # | Model | Overall | Security | Recovery | Usability | Ecosystem | Privacy | Price, USD |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | [Trezor Safe 7](https://walletinsights.io/en/hardware-wallets/trezor-safe-7/) | **85** | 93 | 66 | 84 | 100 | 79 | 249 |
| 2 | [BitBox02 Nova](https://walletinsights.io/en/hardware-wallets/bitbox02-nova/) | **81** | 94 | 66 | 67 | 95 | 80 | 196 |
| 3 | [Trezor Safe 5](https://walletinsights.io/en/hardware-wallets/trezor-safe-5/) | **80** | 86 | 70 | 68 | 98 | 77 | 129 |
| 4 | [BitBox02](https://walletinsights.io/en/hardware-wallets/bitbox02/) | **76** | 82 | 66 | 56 | 95 | 88 | 167 |
| 5 | [Trezor Safe 3](https://walletinsights.io/en/hardware-wallets/trezor-safe-3/) | **76** | 83 | 70 | 57 | 98 | 73 | 59 |
| 6 | [OneKey Pro](https://walletinsights.io/en/hardware-wallets/onekey-pro/) | **75** | 85 | 75 | 82 | 100 | 19 | 278 |
| 7 | [OneKey Pro 2](https://walletinsights.io/en/hardware-wallets/onekey-pro-2/) | **75** | 85 | 75 | 82 | 100 | 19 | 299 |
| 8 | [Keystone 3 Pro](https://walletinsights.io/en/hardware-wallets/keystone-pro-3/) | **74** | 82 | 71 | 67 | 79 | 69 | 149 |
| 9 | [OneKey Neo](https://walletinsights.io/en/hardware-wallets/onekey-neo/) | **73** | 80 | 75 | 82 | 100 | 19 | 179 |
| 10 | [Ledger Stax](https://walletinsights.io/en/hardware-wallets/ledger-stax/) | **71** | 83 | 58 | 71 | 100 | 33 | 399 |
| 11 | [Tangem Wallet (3 Cards)](https://walletinsights.io/en/hardware-wallets/tangem-wallet-3-cards/) | **70** | 78 | 74 | 86 | 77 | 21 | 69.9 |
| 12 | [Foundation Passport Prime](https://walletinsights.io/en/hardware-wallets/foundation-passport-prime/) | **69** | 71 | 80 | 71 | 52 | 67 | 349 |
| 13 | [Keycard Shell](https://walletinsights.io/en/hardware-wallets/keycard-shell/) | **69** | 87 | 71 | 60 | 42 | 66 | 129 |
| 14 | [Ledger Nano X](https://walletinsights.io/en/hardware-wallets/ledger-nano-x/) | **69** | 79 | 58 | 71 | 100 | 33 | 99 |
| 15 | [Tangem Wallet (2 Cards)](https://walletinsights.io/en/hardware-wallets/tangem-wallet-2-cards/) | **69** | 78 | 70 | 86 | 77 | 21 | 54.9 |
| 16 | [Blockstream Jade Plus](https://walletinsights.io/en/hardware-wallets/blockstream-jade-plus/) | **68** | 71 | 66 | 60 | 67 | 77 | 149 |
| 17 | [Ledger Nano Gen5](https://walletinsights.io/en/hardware-wallets/ledger-nano-gen5/) | **68** | 75 | 54 | 76 | 100 | 33 | 179 |
| 18 | [Ledger Nano S Plus](https://walletinsights.io/en/hardware-wallets/ledger-nano-s-plus/) | **68** | 75 | 58 | 64 | 98 | 41 | 69 |
| 19 | [Tangem Ring](https://walletinsights.io/en/hardware-wallets/tangem-wallet-ring/) | **68** | 78 | 70 | 78 | 77 | 21 | 160 |
| 20 | [Blockstream Jade Core](https://walletinsights.io/en/hardware-wallets/blockstream-jade-core/) | **67** | 71 | 66 | 60 | 67 | 71 | 99 |
| 21 | [Ledger Flex](https://walletinsights.io/en/hardware-wallets/ledger-flex/) | **67** | 75 | 54 | 67 | 100 | 33 | 249 |
| 22 | [OneKey Classic 1S](https://walletinsights.io/en/hardware-wallets/onekey-classic-1s/) | **66** | 83 | 54 | 63 | 100 | 19 | 99 |
| 23 | [SafePal S1 Pro](https://walletinsights.io/en/hardware-wallets/safepal-s1-pro/) | **66** | 74 | 54 | 71 | 86 | 38 | 89.99 |
| 24 | [Coinkite Coldcard Mk5](https://walletinsights.io/en/hardware-wallets/coinkite-coldcard-mk5/) | **65** | 77 | 74 | 52 | 37 | 71 | 219 |
| 25 | [Cryptnox Hardware Wallet](https://walletinsights.io/en/hardware-wallets/cryptnox-hardware-wallet/) | **65** | 77 | 70 | 64 | 78 | 21 | 49.9 |
| 26 | [SafePal X1](https://walletinsights.io/en/hardware-wallets/safepal-x1/) | **65** | 75 | 58 | 66 | 86 | 30 | 69.99 |
| 27 | [Coinkite Coldcard Q](https://walletinsights.io/en/hardware-wallets/coinkite-coldcard-q/) | **64** | 77 | 74 | 56 | 37 | 62 | 319 |
| 28 | [OneKey Classic 1S Pure](https://walletinsights.io/en/hardware-wallets/onekey-classic-1s-pure/) | **64** | 83 | 58 | 63 | 90 | 11 | 79 |
| 29 | [SafePal S1](https://walletinsights.io/en/hardware-wallets/safepal-s1/) | **64** | 70 | 54 | 66 | 86 | 42 | 49.99 |
| 30 | [Blockstream Jade Classic](https://walletinsights.io/en/hardware-wallets/blockstream-jade/) | **63** | 61 | 66 | 56 | 67 | 71 | 79 |
| 31 | [Cypherock X1](https://walletinsights.io/en/hardware-wallets/cypherock-x1/) | **63** | 70 | 86 | 54 | 72 | 23 | 99 |
| 32 | [Ellipal X Card](https://walletinsights.io/en/hardware-wallets/ellipal-x-card/) | **62** | 66 | 66 | 75 | 80 | 14 | 69 |
| 33 | [UKey Core 26](https://walletinsights.io/en/hardware-wallets/ukey-core-26/) | **60** | 72 | 58 | 73 | 63 | 17 | 258 |
| 34 | [Ellipal Titan 2](https://walletinsights.io/en/hardware-wallets/ellipal-titan-2/) | **58** | 52 | 58 | 76 | 80 | 21 | 169 |
| 35 | [Ngrave Zero](https://walletinsights.io/en/hardware-wallets/ngrave-zero/) | **56** | 61 | 58 | 66 | 70 | 15 | 398 |
| 36 | [Ellipal Titan Mini](https://walletinsights.io/en/hardware-wallets/ellipal-titan-mini/) | **55** | 52 | 51 | 76 | 73 | 21 | 99 |
| 37 | [CoolWallet Pro](https://walletinsights.io/en/hardware-wallets/coolwallet-pro/) | **49** | 55 | 38 | 62 | 80 | 5 | 149 |
| 38 | [Bitkey](https://walletinsights.io/en/hardware-wallets/bitkey-hardware-wallet/) | **42** | 48 | 51 | 77 | 51 | 32 | 250 |
<!-- ratings:end -->

Category weights: security 30%, recovery 20%, usability 20%, ecosystem 15%,
privacy 15%. If security is below 50, the overall score is multiplied by
0.8. Value is a separate score and is not part of the overall rating.

## Wallet fields

| Field | Meaning |
|---|---|
| `slug` | Stable identifier of the model |
| `name`, `brand` | Model name and manufacturer |
| `review_url` | Full review on walletinsights.io |
| `price_usd` | Manufacturer list price, USD |
| `release_year` | Year of release |
| `discontinued` | No longer sold |
| `rating_overall` | Overall rating, 0–100 |
| `rating_security`, `rating_recovery`, `rating_usability`, `rating_ecosystem`, `rating_privacy` | Category scores, 0–100 |
| `rating_value` | Value for money, 0–100 (separate from the overall rating) |
| `secure_element`, `secure_element_level` | Secure element chip and its stated certification, e.g. EAL6+ |
| `open_source_scope` | `firmware`, `partial`, `client` (companion app only) or `none` |
| `usb`, `bluetooth`, `nfc`, `qr`, `microsd` | Connectivity |
| `ios`, `android` | Works with the phone platform |
| `networks_count` | Blockchain networks supported, where known |
| `bitcoin_mode` | `bitcoin_only`, `optional_bitcoin_only` (separate firmware) or `multi_coin` |
| `shamir_backup`, `passphrase` | SLIP-39 Shamir backup; optional passphrase (25th word) |
| `wallet_apps` | Third-party wallet apps documented to work with the device, `;`-separated |
| `signing_erc20_approve` | What the device screen shows for an ERC-20 token approval: `decoded`, `not_decoded`, `phone_only` (no screen), `not_applicable` (Bitcoin-only) or `undocumented` |
| `signing_eip712` | Same for EIP-712 typed data: `decoded`, `hash_only`, `not_supported`, `phone_only`, `not_applicable` or `undocumented` |
| `signing_unknown_contract` | What the device does with a contract call it cannot decode: `blocked_until_enabled` (refused until blind signing is on), `warning`, `raw_data`, `phone_only`, `not_applicable` or `undocumented` |
| `staking_own_app` | Networks the maker documents for staking from the device in its own app (tickers), `;`-separated |
| `staking_third_party` | Networks the maker's own guides stake through an external app, as `TICKER (app)`, `;`-separated |
| `updated_at` | Last change to the model's data |

Incident fields are described in `data/security-incidents.json` (`fields`).

## Corrections

Manufacturers: see [MANUFACTURERS.md](MANUFACTURERS.md) for every field, what counts
as a source and how to submit a new model ([data sheet](templates/wallet-data.xlsx)).

Open an issue with the field, the value you believe is correct and a
public source (manufacturer documentation, release notes, audit report,
certificate). Corrections change scores only through the formula. Unknown
values earn no points: a feature is credited only when a source confirms
it.

## Disclosure

walletinsights.io earns affiliate commissions from some manufacturers'
stores. Commissions do not enter the formula, and no manufacturer can pay
for a score or a position.

## Citation

> WalletInsights (2026). *WalletInsights hardware wallet ratings and
> security incidents* [Data set]. Zenodo.
> https://doi.org/10.5281/zenodo.24104206

When you use the data on the web, link to walletinsights.io or to the
model's `review_url`.
