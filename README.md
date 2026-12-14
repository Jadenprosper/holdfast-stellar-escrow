# Holdfast — pay-on-delivery escrow on Stellar

Built by @drakegmi for Stellar Hacks: Full Orbit (deadline Dec 29, 2026).

Small online sellers lose sales because buyers fear paying first; buyers fear
sellers vanishing. Holdfast locks the buyer's payment in escrow from a
shareable link, the seller ships, the buyer confirms delivery and funds
release. If the buyer never confirms, a 7-day time predicate auto-releases.
If the seller never ships, the buyer reclaims after the deadline. Every
completed escrow is a portable onchain trust receipt for the seller.

## Live testnet proof (verify it yourself)
- Escrow lock (25 XLM claimable balance): https://stellar.expert/explorer/testnet/tx/d3c04222c6a626ef7cd7e502e162853185d1f9bcba4928699361eb2fd789305f
- Release to seller: https://stellar.expert/explorer/testnet/tx/dcf0577d17166e8188a385b2fcdcc90a46b17a8a037c10c53fad3841637c14c1
- Claimable balance ID: `00000000a8418ca5efd2e08e0b44456feae8f3a85e369dbbf4bbe38976c2a98123797fb4`
- Seller: `GACKWFCYQMAXRYVWD6WCPWU5V2XLNW2IFKZN6KQRTT4CI66EOFAK352N`
- Buyer: `GAEWB76JH6Y3WG7LUBOUQLXNH25QWPA25KW7IK3YUHP3ANCSAS6F6L7S`
- Full record: `testnet-proof.json`

Mechanism: Stellar claimable balances. Seller claimant can claim on buyer
confirmation; buyer claimant predicate is `NOT before(deadline)`, enabling
reclaim/auto-release timing. Soroban contract design/source is in
`contract/src/lib.rs` (not deployed: no Rust/Soroban toolchain in the build
environment; the claimable-balance flow above is the live equivalent).

## Run it
```sh
# frontend (static, no build)
python3 -m http.server 8000
# open http://localhost:8000

# reproduce the testnet escrow flow
npm install
node scripts/testnet-demo.mjs   # friendbot-funds buyer+seller, locks escrow
```
Note: Horizon transaction submission through the JS SDK timed out in our
environment; submitting the signed XDR directly to
`POST https://horizon-testnet.stellar.org/transactions` succeeded and
produced the proof transactions above.

## Screens
1. Create escrow — item, amount, seller address, shareable buyer link.
2. Escrow status — funded → shipped → confirmed → released timeline.
3. Seller trust page — completed escrows and receipt links.
