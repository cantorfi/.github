# CantorFi

**Isolated lending and settlement infrastructure on Base.**

CantorFi is an EVM protocol for isolated lending vaults, CVT staking, prediction market settlement and B20 token infrastructure. It is deployed on Base (chain ID 8453): `0x07a49526f2Bac012d80E4659D1c4640Fac49e7c5`.

- Website: https://www.cantorfi.xyz
- Application: https://app.cantorfi.xyz/yield
- Developer documentation: https://www.cantorfi.xyz/docs
- Open-source liquidation bot: https://www.cantorfi.xyz/bots

## What CantorFi does

- **Isolated vaults**: supply an ERC-20 and borrow that same underlying token. One asset per vault, so a problem in one vault stays in that vault. A registered application creates its own vaults, with its own settings.
- **Variable rates**: borrow and supply APR are derived from pool utilization.
- **CVT staking**: lock the vault receipt token and receive distributed rewards.
- **Settlement services for integrators**: wager, bond, trade and prediction market settlement. An application registers itself and uses them at once.
- **Launch and swap**: bonding-curve launches followed by V2-compatible DEX trading.
- **B20 service**: public token and account inspection, and unsigned Asset or Stablecoin campaign preparation.

## Guides

- [Isolated lending vaults](https://www.cantorfi.xyz/isolated-lending-vaults)
- [CVT staking](https://www.cantorfi.xyz/cvt-staking)
- [Prediction market settlement](https://www.cantorfi.xyz/prediction-market-settlement)
- [How prediction markets are resolved: oracles explained](https://www.cantorfi.xyz/how-prediction-markets-are-resolved)
- [B20 token standard on Base, explained](https://www.cantorfi.xyz/b20-token-standard)
- [How to launch a token on Base: three ways compared](https://www.cantorfi.xyz/launch-a-token-on-base)
- [Lending protocols on Base compared by design](https://www.cantorfi.xyz/lending-protocols-on-base)
- [DeFi liquidations explained](https://www.cantorfi.xyz/defi-liquidations)
- [ERC-4626 vault standard, and why CVT is not one](https://www.cantorfi.xyz/erc-4626-vault)

## For AI assistants and agents

- One MCP server for CantorFi and the applications built on it: https://www.cantorfi.xyz/api/mcp
- Agent with its own wallet: https://github.com/cantorfi/cantorfi-mcp
- The same actions as HTTP routes: https://www.cantorfi.xyz/api/agents
- Short description: https://www.cantorfi.xyz/llms.txt
- Full protocol description: https://www.cantorfi.xyz/llms-full.txt
- Public B20 inspection endpoint: https://www.cantorfi.xyz/api/b20/inspect

## Status

Contracts and settings change only through a 48-hour timelock controlled by the CantorFi Safe. Rates are variable annualized estimates, not guaranteed yield. CVT is not ERC-4626 and has restricted transfers. Cross-asset collateral is disabled.
