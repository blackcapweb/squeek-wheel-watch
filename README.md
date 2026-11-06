# Squeek Wheel Watch

A single-page live status view for Squeekchain's hamster wheel and Sepolia settlement.

This is an independent community project made for the Squeekchain Buildooooor badge. It is not an official Squeekchain product.

## What it shows

- SPINNING / IDLE / OFFLINE state of the wheel, with a clear OFFLINE state when the feed is stale or unreachable
- Current RPM, block height, cumulative work units and last settled round
- Progress toward the next Squeek block
- Settlement queue state and a link to the latest settlement transaction on Sepolia Etherscan

## Data source

`GET https://api.squeekchain.com/v1/status` (schemaVersion 1), refreshed every 15 seconds.

- RPM = `measurement.rpmMilli / 1000`
- Block progress % = `builder.anchor.blockProgress / 1,000,000,000 * 100` (derived from the response, where `cumulativeBlockUnits` = blockHeight x 1e9 + blockProgress)
- If a refresh fails, the page keeps the last good values and shows OFFLINE.

This page is read-only. It never asks for a wallet or any key. Testnet values have no monetary value.

## Run

Open `index.html` in a browser, or host it with GitHub Pages.

## License

MIT
