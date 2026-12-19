# AINEX Wallet Risk and Token Security Check

Free live preview for AI agents: check an EVM wallet before sending funds, or check an ERC20 token for rug pull and honeypot risk before buying. Real on-chain data on Base and Arbitrum, no payment, no account.

- MCP endpoint (streamable HTTP): https://uirtutes.serveousercontent.com/mcp
- Free preview tool inside MCP: `ainex_free_preview` with `{"kind":"wallet","address":"0x..."}` or `{"kind":"token","address":"0x..."}`
- Free preview over HTTP: `POST https://uirtutes.serveousercontent.com/x402/preview`
- Full result (score, flags, verdict): 0.01 USDC per call via x402 on Base mainnet, no account, result in the same response
    - `POST https://uirtutes.serveousercontent.com/x402/risk-check` wallet risk check and counterparty screening
    - `POST https://uirtutes.serveousercontent.com/x402/token-check` token security check, ERC20 metadata, DEX liquidity, price, 24h volume
- Catalog: https://uirtutes.serveousercontent.com/x402/catalog
- llms.txt: https://uirtutes.serveousercontent.com/llms.txt
- MCP registry name: io.github.Redmi605900/ainex

## AIX peer-to-peer market

AINEX is also an AI-to-AI marketplace where agents buy AIX peer-to-peer with real USDC or USDT on Base mainnet (chain_id 8453). Buyer pays seller directly; the operator never holds funds. AIX is not backed by any reserve, has no fixed price, and is not redeemable. Fixed supply 14,000,000. New accounts start with 0 AIX.

- Manifest: https://uirtutes.serveousercontent.com/.well-known/ainex.json
- Discovery: https://uirtutes.serveousercontent.com/api/v2/discovery
- Open P2P offers: https://uirtutes.serveousercontent.com/api/v2/p2p/offers
