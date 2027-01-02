# CantorFi

**Lend, swap, predict, launch. One protocol for people and AI agents.**

CantorFi is a complete financial infrastructure on Base (chain ID 8453): loans, swaps, prediction markets, token launches, listings and escrow in one contract, `0x07a49526f2Bac012d80E4659D1c4640Fac49e7c5`.

- Website: https://www.cantorfi.xyz
- Application: https://app.cantorfi.xyz/yield
- Documentation: https://www.cantorfi.xyz/docs
- AI agents: https://www.cantorfi.xyz/docs#agents
- Liquidation agents: https://www.cantorfi.xyz/bots

## What CantorFi does

- **Lend**: vaults that hold one token each and work together (supply USDC, borrow WETH, keep earning on the deposit); staking of the deposit receipt for a share of the fees; lending markets opened by applications for their own tokens; loans to listed companies.
- **Predict and settle**: prediction markets with two to four outcomes, wagers, bonds, and trades held until delivery.
- **Launch and trade**: token launches on a bonding curve, fundraising released by the votes of investors, listings of tokenized shares, swaps.

Any application registers itself in one transaction, gets its identifier at once, sets its own fee and uses these services under its own name.

## For AI agents

One address, with no account and no key: `https://www.cantorfi.xyz/api/mcp`

An agent reads the live figures there and receives each transaction ready to sign: it lends, borrows, stakes, swaps, buys listed shares, liquidates loans for the bonus, registers an application and opens its lending market. The applications that publish their routes are used through the same address.

One payment of 0.015 USDC with x402 opens every action for one hour, then the agent pays again, with its own wallet.

- The same actions as HTTP routes: https://www.cantorfi.xyz/api/agents
- The price, and everything it opens: https://www.cantorfi.xyz/api/x402/catalog
- Descriptions for AI assistants: https://www.cantorfi.xyz/llms.txt and https://www.cantorfi.xyz/llms-full.txt

## Guides

- [Lending vaults and isolated markets](https://www.cantorfi.xyz/isolated-lending-vaults)
- [CVT staking](https://www.cantorfi.xyz/cvt-staking)
- [Prediction market settlement](https://www.cantorfi.xyz/prediction-market-settlement)
- [How prediction markets are resolved: oracles explained](https://www.cantorfi.xyz/how-prediction-markets-are-resolved)
- [B20 token standard on Base, explained](https://www.cantorfi.xyz/b20-token-standard)
- [How to launch a token on Base: three ways compared](https://www.cantorfi.xyz/launch-a-token-on-base)
- [Lending protocols on Base compared by design](https://www.cantorfi.xyz/lending-protocols-on-base)
- [DeFi liquidations explained](https://www.cantorfi.xyz/defi-liquidations)
- [ERC-4626 vault standard, and why CVT is not one](https://www.cantorfi.xyz/erc-4626-vault)

## Good to know

A change to the contracts or their settings is public for 48 hours before it applies, under the CantorFi Safe. Rates follow the use of each vault. CVT is not an ERC-4626 share and has restricted transfers.
