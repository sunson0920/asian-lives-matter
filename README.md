# $ALM site v2 (static, no build)

Plain static files for Vercel: `index.html` + images + 5 woff2 fonts at the root, plus `flag-xx.svg` country-flag SVGs (flag-icons, MIT).

## Switching chain (the one thing you edit)

Open `index.html`, find `const CONFIG = {` near the bottom, and change two lines:

```js
const CONFIG = {
  chain: "solana",                    // was "TBA"
  ca: "REAL_CONTRACT_ADDRESS_HERE",   // was "0xcomingsoon"
  ...
};
```

Supported `chain` values: `solana`, `bsc` (BNB Chain), `ethereum`, `base`, `tron`, or `TBA`.
Aliases also work: `sol`, `bnb`, `eth`, `trx`.

That one change re-renders the whole page from JS: chain name, DEX name, native coin,
CA (full + shortened), Buy / Chart / Explorer links, the live DexScreener chart section,
the how-to-buy wording (wallet, native coin, DEX), the footer links and the page title.
While `ca` is `0xcomingsoon` (or `chain` is `TBA`), Buy / Chart / Explorer show a
"Coming soon" chip, the copy button shakes instead of copying, the chart section stays hidden,
and the title / meta tags don't mention any chain.

| chain | Buy | Chart | Explorer | native |
|---|---|---|---|---|
| solana | Pump.fun (+ Raydium, Jupiter links) | DexScreener solana | Solscan | SOL |
| bsc | PancakeSwap | DexScreener bsc | BscScan | BNB |
| ethereum | Uniswap | DexScreener ethereum | Etherscan | ETH |
| base | Uniswap (+ Aerodrome link) | DexScreener base | BaseScan | ETH |
| tron | SunPump (+ SunSwap link) | DexScreener tron | Tronscan | TRX |

## Other knobs in CONFIG

- `links: { x: "https://x.com/...", telegram: "https://t.me/..." }` - empty = hidden / "Soon" chip.
- `overrides: { dexName, buyUrl, chartUrl, explorerUrl, nativeSymbol }` - override any preset value
  (e.g. a Pump.fun token that has graduated, or a specific DexScreener pair URL). Leave `""` for the preset.
- `extraStats: [{ k: "Tax", v: "0 / 0" }]` - add tokenomics tiles. Only add real numbers.
- `supply` - total supply shown in tokenomics (currently 1,000,000,000).

## Adding a new chain

Add one entry to the `CHAINS` object (copy the `base` block) with `name`, `dex`, `native`, `buy(ca)`,
`chart(ca)`, `embed(ca)`, `explorer(ca)`, `wallet`, `gas`. Then use its key in `CONFIG.chain`.

## Safety notes

- The chain and CA are deliberately NOT readable from the URL (no `?ca=` param), so nobody can send a
  link to your domain that shows a fake contract address.
- X posts are embedded with the official `platform.twitter.com/widgets.js` (dark theme). If they fail to load
  (blocker / offline) the quoted text of each post stays visible.
- Reference-site learnings were applied as ideas only; no text or images were copied.

## Deploy

Push these files to the repo root (replace the old `index.html`), Vercel redeploys automatically.
Preview locally: `python3 -m http.server` in this folder.
