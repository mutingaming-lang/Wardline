# Wardline

Plain-language signature checks and approval revoking for Elysium and other EVM chains.

- **Signature inspector**: paste EIP-712 typed data, a transaction, calldata, a raw hash or a text message. Detects Permit2 batches, EIP-2612 permits, zero-price Seaport listings, unlimited approvals, setApprovalForAll and blind eth_sign. Runs entirely in the browser.
- **Approval scanner**: reads Approval and ApprovalForAll logs through the connected wallet's RPC, checks which are still live, and proposes revoke transactions.
- **Wallets**: MetaMask, OKX, Bitget, Rabby, Trust, Coinbase via EIP-6963, legacy providers as fallback.

## Run locally

```sh
python3 -m http.server 8766
# open http://127.0.0.1:8766
```

Static files, no build. Deploy to any static host (GitHub Pages: branch `main`, folder `/`).

## Files

- `index.html`: the site
- `logo/`: W-shield mark, icon and wordmark, black and white, SVG + PNG
- `wallets/`: wallet logos from @web3icons/core; trademarks belong to their owners

Rules catch known patterns and cannot promise a request is safe. Wardline is independent and not affiliated with Elysium or any wallet.
