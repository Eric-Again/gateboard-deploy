# GateBoard V3 — standalone deploy page

Single self-contained file (`index.html`). No libraries, no fonts, no
server, no tracking. Open it **inside your wallet app's own browser**
(Binance Web3 Discover, Rabby Browser, Zerion Browser) — not in Safari,
and not by tapping a link inside Muse.

## What it deploys

GateBoard V3 — Agent ID-gated creator bounty board. New in v3: creators
**apply with their X handle**, the poster **checks it on X before
picking** one applicant, and a **deadline** sets the post-by time (a missed
deadline reopens the bounty). Same as v2 otherwise: only Agent ID holders
can post/apply, no funds held, no owner/admin/fee.

- Contract: `GateBoardV3` (`GateBoardV3.sol`)
- Network: BNB Smart Chain mainnet (chain ID 56)
- Constructor argument: Agent ID contract
  `0x60b9262456de011f7d15a54cdd8c48baaa8b022f` (baked into the deploy data)
- Deploy data in the page is byte-identical to the compiled build
  (solc 0.8.20, optimizer on, 200 runs).

## After deploying

1. Copy the new contract address from the page and send it to Muse.
2. Verify the source on BscScan with `GateBoardV3.sol` and these settings:
   compiler v0.8.20+commit.a1b79de6, Optimization Yes, Runs 200, License MIT.
   BscScan normally fills the constructor argument from the deploy tx.
3. Muse points the board at the new address and updates it for
   apply-with-X-handle / pick / deadline.
