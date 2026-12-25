---
title: "Asia Coin (ASIA) Whitepaper"
version: "3.2 draft"
date: "December 2026"
---

# Asia Coin (ASIA) Whitepaper

Version 3.2 draft, December 2026. Earlier versions are in [`archive/`](archive/) and listed in [CHANGELOG.md](CHANGELOG.md).

## 1. Summary

ASIA is a fixed-supply ERC-20 token on Ethereum. It gives holders discounts and a payment option across a small set of trading products: ASIA Perps and UNSTOPPABLE on [AsiaX](https://asiax.live), the [Fundex Trading](https://fundex.trading) prop-trading platform, and white-label versions of these products sold to other businesses.

Everything in this paper that concerns the token can be checked on-chain. Code and data are public at [github.com/asia-coin](https://github.com/asia-coin).

## 2. The token

| Property | Value |
| --- | --- |
| Network | Ethereum mainnet |
| Contract | `0xf519381791c03dd7666c142d4e49fd94d3536011` |
| Standard | ERC-20, 18 decimals |
| Total supply | 100,000,000 ASIA, created once in April 2021 |
| Minting | None. The contract has no mint function |
| Admin control | None. No owner, pause, blacklist or upgrade function |
| Audit | No third-party audit yet. Internal review: [asia-token/REVIEW.md](https://github.com/asia-coin/asia-token/blob/main/REVIEW.md) |

The contract source is verified on Etherscan and republished with tests in [asia-token](https://github.com/asia-coin/asia-token).

Legacy copies of ASIA exist on BNB Smart Chain and Polygon. They were created through the Multichain bridge, which stopped operating in 2023. Only the Ethereum contract is supported.

## 3. Supply

ASIA has no burn function. Tokens are burned by sending them to an unspendable address, so `totalSupply()` always reads 100,000,000. The live breakdown is published daily at [asia-coin.github.io/asia-supply](https://asia-coin.github.io/asia-supply/):

- **Burned**: 19,000,305 ASIA as of December 2026.
- **Locked in the legacy bridge**: about 2.18M ASIA behind the BSC and Polygon copies.
- **Held by the team**: listed wallet by wallet in [`wallets.json`](https://github.com/asia-coin/asia-supply/blob/main/wallets.json).
- **Circulating**: what remains.

## 4. Utility

### Live today

| Product | What ASIA does |
| --- | --- |
| Fundex Trading | Accepted as payment for evaluations, with an extra 10% discount. Holding 1,000+ ASIA in the signing wallet gives 10–20% off evaluations |
| ASIA Perps | Holding ASIA in the trading wallet lowers the AsiaX fee: 1,000 ASIA takes 25% off, 10,000 takes 50% off, and 100,000 removes it. ASIA on Ethereum and Arbitrum counts together |
| UNSTOPPABLE swap comparison | Holding 1,000+ ASIA reduces the UNSTOPPABLE swap fee by 25–100% |
| Fundex weekly competition | Since the week ending 14 December 2026, the top 3 traders each week receive an ASIA bonus (100, 50 and 25 ASIA) on top of the free-evaluation prize. AsiaX sends it to the winner's sign-in wallet on Ethereum within 7 days |
| White-label licences | Businesses that run ASIA Perps, UNSTOPPABLE or Fundex under their own brand get 10% off setup, monthly or licence fees paid in ASIA |

### Rolling out

- Trading and referral rewards paid in ASIA.

### Planned

- Holder governance over fees, new venues and rewards.

Items under "Rolling out" and "Planned" are intentions, not commitments, and may change. ASIA is a utility token, not an investment.

## 5. The products

**ASIA Perps** routes perpetual futures orders to the lowest-cost venue across seven decentralised exchanges: Hyperliquid, Lighter, Aster, Orderly, GMX, Ostium and Pacifica. Users trade from their own wallets; AsiaX does not hold deposits. It also lists up to 40 Hyperliquid traders, chosen by fixed rules from public data, with every trade they have open. A user can fill in the same trade, but chooses the size and confirms it; nothing is traded automatically. The list is information, not advice. ASIA Perps is not available to people in the United States.

**UNSTOPPABLE** ([swap.asiax.live](https://swap.asiax.live)) compares non-custodial cross-chain swap routes through THORChain, Maya, atomic swaps and instant exchanges, and shows who holds the coins while they are in transit.

**Fundex Trading** is a prop-trading platform run by a separate company. Traders pay for an evaluation on a simulated account covering 180+ markets, including forex, and if they pass, receive a funded account. A free weekly competition awards evaluations, plus the ASIA bonus above.

**White-label.** All three products are offered to other businesses under their own brand, either hosted by AsiaX or as a source licence. Terms and prices are on [asiax.live/white-label](https://asiax.live/white-label). Fundex white-labels are provided with the partner company that runs Fundex.

## 6. Distribution

<!-- TODO: fill in once the distribution plan is final. Keep to what has been decided. -->
The team holds most of the supply. A distribution plan that releases it through product usage rewards, liquidity incentives and community programs is being finalised and will be published here, with every allocation wallet listed in asia-supply.

## 7. History

| Date | Event |
| --- | --- |
| April 2021 | ASIA deployed on Ethereum with 100,000,000 supply; source verified on Etherscan |
| 2021–2022 | Listed on P2B, IndoEx and Uniswap; bridged to BNB Smart Chain and Polygon through Multichain |
| March 2022 | Whitepaper 2022 published, focused on a crypto-to-diamond exchange |
| 2023 | Multichain bridge stops operating; bridged copies become legacy |
| 2026 | AsiaX relaunched around ASIA Perps and UNSTOPPABLE; Fundex accepts ASIA |

The diamond-exchange, staking and "ASIA PAY" plans described in the 2022 whitepaper were not carried forward. That paper is kept in [`archive/`](archive/) for reference.

## 8. Risks

- ASIA trades with low liquidity. Its price can move sharply.
- The team holds most of the supply. Transfers from team wallets are visible in asia-supply.
- The contract has not had a third-party audit.
- The products that give ASIA its utility are early-stage. If they do not grow, demand for ASIA may not either.
- Crypto-asset rules differ by country and change often.

## 9. Disclaimer

This paper describes the ASIA token and related products. It is not an offer to sell or a solicitation to buy any asset, and it is not financial, legal or tax advice. Statements about future plans may not happen.
