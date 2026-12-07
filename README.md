# Simorgh — Telegram Paid-Group Gatekeeper

**Sell access to paid Telegram groups, without touching a payment processor.**

Simorgh is a self-hosted kit for Telegram community owners. Members pay in USDT; Simorgh verifies the payment on-chain by itself, issues a single-use invite link, reminds members before expiry, and removes them when the membership ends. No card processor, no chargebacks, no manual checking.

## How it works

1. The member picks a plan in the bot and gets a payment address + exact amount.
2. Simorgh watches the chain and confirms the payment automatically (≥15 confirmations on BSC BEP20, ≥19 on TRC20).
3. A single-use invite link is issued; when it is used, it dies.
4. Before expiry the member gets reminders; on expiry, access ends automatically.
5. The owner runs everything from an in-Telegram admin panel and receives a daily backup in their own Telegram. A lost server is recovered with the licence code alone.

## Features

- USDT payments on **BNB Smart Chain (BEP20)** and **TRON (TRC20)**, verified on-chain
- Up to **3 paid groups** per licence
- **11 languages** for members *and* the admin panel: EN, FA, AR, RU, HI, ID, PT, ES, TR, UK, UZ
- Trial, activation and renewal handled by signed licence codes (ECDSA)
- Promoter programme: 30–40% commission, weekly USDT payouts
- Policy-exact refunds: full refund within 7 days if the licence was never activated, or if the team cannot get it running in a support session

## Pricing (total cost of ownership)

| | Simorgh | Typical rival gateway |
|---|---|---|
| 2-year cost | **$99.99** (founding $79.99) | $597+ |
| Groups | 3 | 1 |
| Cut of your sales | 0% | ~0.8% per payment |
| Member languages | 11 | ~5 |

## Status

v1.0 locked and hash-verified (20/20 files). Sales bot, promo bot and an 19-page product site are built; hardening sprint closed the critical audit findings (sales 25/25, hardening 43/43, product↔server contract 34/34 tests).

## Tech

Python · Telegram Bot API · on-chain verification (BSC / TRON) · ECDSA licensing · SQLite

---
*Built by Simorgh Studio — contact via the profile page.*
