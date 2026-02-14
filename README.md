# Floor Prices (Flooring Co)

A showcase app for **apps.fun** that turns NFT floor prices into a *tradeable, dividend-bearing “index token”*.

> Note: there is an existing stub file `floor-prices-flooring-co` in repo root. This folder is the real scaffold.

## Core loop (MVP)
1. Pick a collection (start with 1 hardcoded).
2. Fetch floor price from a simple price source.
3. Users buy/sell an apps.fun-launched token whose UX “index level” tracks the floor.
4. Token holders earn dividends (via apps.fun fee split).

## apps.fun surface used
- `AppsFun.deployAndLaunch` (optional)
- `quoteSwapExactETHForTokens` + `swapExactETHForTokens`
- `ERC20.balanceOf` gating tiers

## MVP scope
- Vite + wagmi/viem UI
- 1 collection
- Token-gated premium view (chart + alerts)

## TODO
- Decide chain (Base vs Sepolia) once QA env is finalized
- Add minimal UI scaffold
