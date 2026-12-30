# NoLimitNodes

[NoLimitNodes](https://nolimitnodes.com) runs Solana infrastructure: RPC nodes, Yellowstone gRPC, shred feeds, decoded data streams and historical datasets.

This organization holds our open-source tools, bots and references for Solana developers. Each repository runs on its own and links to the guide or product page it belongs to.

[Website](https://nolimitnodes.com) · [Docs](https://nolimitnodes.com/docs) · [Academy](https://nolimitnodes.com/academy) · [Blog](https://nolimitnodes.com/blog)

## Solana RPC

- [solana-rpc-endpoints](https://github.com/no-limit-nodes/solana-rpc-endpoints): Free Solana RPC endpoints, tested for latency, slot lag and method support
- [solana-rpc-snippets](https://github.com/no-limit-nodes/solana-rpc-snippets): Copy-paste Solana RPC API snippets in curl, TypeScript, JavaScript and Python
- [solana-rpc-benchmark](https://github.com/no-limit-nodes/solana-rpc-benchmark): Benchmark latency, error rate and slot lag across Solana RPC endpoints
- [helius-rpc-alternative](https://github.com/no-limit-nodes/helius-rpc-alternative): Migration kit for moving a codebase to another Solana RPC endpoint
- [send-solana-transactions-that-land](https://github.com/no-limit-nodes/send-solana-transactions-that-land): Send Solana transactions with the right blockhash, compute limit and priority fee
- [solana-priority-fee-api](https://github.com/no-limit-nodes/solana-priority-fee-api): Live Solana priority fee and tip estimates
- [solana-token-holders](https://github.com/no-limit-nodes/solana-token-holders): Get every holder of an SPL or Token-2022 token with one RPC call
- [rpcx-examples](https://github.com/no-limit-nodes/rpcx-examples): Custom read-only Solana RPC methods for many wallets in one call

Product pages: [Solana RPC nodes](https://nolimitnodes.com/products/rpc-nodes) · [Solana WebSocket API](https://nolimitnodes.com/products/wss-nodes)

## Yellowstone gRPC and streaming

- [yellowstone-grpc-typescript-client](https://github.com/no-limit-nodes/yellowstone-grpc-typescript-client): Yellowstone gRPC client in TypeScript with filters, keepalive and reconnects
- [solana-programs-data-streaming-reference](https://github.com/no-limit-nodes/solana-programs-data-streaming-reference): Solana streaming gRPC clients in seven languages
- [every-solana-program-decoded](https://github.com/no-limit-nodes/every-solana-program-decoded): Instruction and event reference for 37 Solana programs
- [hyperpipes-consumers](https://github.com/no-limit-nodes/hyperpipes-consumers): Read decoded Solana events from Kafka, Redpanda, Redis, NATS and ClickHouse
- [solana-new-pool-alert-bot](https://github.com/no-limit-nodes/solana-new-pool-alert-bot): Detect new Raydium, Meteora, Orca and PumpSwap pools over Yellowstone gRPC
- [solana-mev-data-reference](https://github.com/no-limit-nodes/solana-mev-data-reference): Definitions and a JSON Schema for Solana MEV, arbitrage and DEX data

Product pages: [Yellowstone gRPC nodes](https://nolimitnodes.com/products/grpc-nodes) · [Program streams](https://nolimitnodes.com/products/program-streams)

## Solana shreds

- [jito-shredstream-proxy-setup](https://github.com/no-limit-nodes/jito-shredstream-proxy-setup): Install and run the Jito shredstream proxy on Linux
- [jito-shredstream-alternative](https://github.com/no-limit-nodes/jito-shredstream-alternative): Migration kit for moving Solana shred feeds to a new provider
- [shredstream-proxy](https://github.com/no-limit-nodes/shredstream-proxy): Drop-in fork of jito-shredstream-proxy in Rust
- [Shred_Bench](https://github.com/no-limit-nodes/Shred_Bench): Compare raw Solana shred feeds on one host

Product pages: [Solana Shredstream](https://nolimitnodes.com/products/shredstream) · [Jito Shreds](https://nolimitnodes.com/products/jito-shreds)

## PumpFun and tokens

- [pumpfun-api](https://github.com/no-limit-nodes/pumpfun-api): Self-hosted pump.fun API for price, bonding curve, trades and launches
- [pumpfun-historical-data](https://github.com/no-limit-nodes/pumpfun-historical-data): Pump.fun historical data sample with DuckDB backtesting recipes
- [pumpfun-sniper-bot](https://github.com/no-limit-nodes/pumpfun-sniper-bot): Open-source pump.fun sniper bot with paper trading by default
- [pumpfun-telegram-alert-bot](https://github.com/no-limit-nodes/pumpfun-telegram-alert-bot): Pump.fun launch, graduation and whale alerts to Telegram or Discord
- [dexscreener-api-alternative](https://github.com/no-limit-nodes/dexscreener-api-alternative): Self-hosted token price, liquidity and pool API for Solana
- [solana-token-risk-scanner](https://github.com/no-limit-nodes/solana-token-risk-scanner): Check mint authority, freeze authority and risky Token-2022 extensions

Product pages: [PumpFun API](https://nolimitnodes.com/products/pumpfun-data) · [Pump.fun historical data](https://nolimitnodes.com/products/historic-pump-fun)

## Trading bots and wallets

- [solana-copy-trading-bot](https://github.com/no-limit-nodes/solana-copy-trading-bot): Mirror a Solana wallet's buys and sells in real time
- [SOL-dex-arbitrage-scanner](https://github.com/no-limit-nodes/SOL-dex-arbitrage-scanner): Rank Solana DEX arbitrage opportunities by net edge after fees
- [solana-wallet-pnl-tracker](https://github.com/no-limit-nodes/solana-wallet-pnl-tracker): Estimate realized PnL and open positions for a Solana wallet
- [solana-wallet-alerts](https://github.com/no-limit-nodes/solana-wallet-alerts): Monitor Solana wallets over WebSockets with Telegram and Discord alerts

Product pages: [Enhanced streams](https://nolimitnodes.com/products/datastreams)

## Historical data

- [hyperliquid-historical-data](https://github.com/no-limit-nodes/hyperliquid-historical-data): Hyperliquid historical data sample with DuckDB backtesting recipes
- [nolimitnodes-solana-data-examples](https://github.com/no-limit-nodes/nolimitnodes-solana-data-examples): DuckDB and Python examples for Solana swap and block datasets
- [solana-block-archive-verifier](https://github.com/no-limit-nodes/solana-block-archive-verifier): Verify a Solana block archive against SHA-256 manifests

Product pages: [Trading datasets](https://nolimitnodes.com/products/trading-datasets) · [Historical blocks](https://nolimitnodes.com/products/historical-blocks)
