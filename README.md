<p align="center"><img src="https://raw.githubusercontent.com/X402blockchains/x402blockchain/main/branding/github-header.svg" alt="X402blockchains" width="100%"></p>

# Awesome x402

A focused resource guide maintained by [X402blockchains](https://x402blockchains.com). Independent community curation; inclusion is not an endorsement.

## Start here

- [x402](https://x402.org/) — protocol introduction and ecosystem.
- [Protocol source and specifications](https://github.com/x402-foundation/x402) — upstream implementation, SDKs and specifications.
- [Coinbase development fork](https://github.com/coinbase/x402) — Coinbase's development fork of the protocol repository.
- [Official examples](https://github.com/x402-foundation/x402/tree/main/examples) — start from maintained upstream integrations.

## Explore the ecosystem

- [X402blockchains](https://x402blockchains.com) — project discovery and payment exploration.
- [x402scan](https://www.x402scan.com/) — ecosystem explorer.
- [Agent402](https://agent402.tools/base) — Base seller discovery and activity views.
- [Lordevo Agent Directory](https://lordevo.com/agents) — read-only directory of x402 pay-per-call APIs and MCP servers with a search API and a remote MCP server; marks x402 listings whose live 402 quote matches the listed price. [Documentation](https://lordevo.com/llms.txt)

- [Extract JSON](https://extract-json.mintfacts.workers.dev) — Text-to-schema-valid-JSON API on Base USDC via x402 at $0.002 per successful call, with a free /extract-lite endpoint and an MCP endpoint at /mcp. ([Docs](https://extract-json.mintfacts.workers.dev/llms.txt))

- [BaseGuard402](https://x402.baseguard402.xyz) — Base mainnet x402 API suite and MCP tools paid in USDC. [OpenAPI](https://x402.baseguard402.xyz/openapi.json) · [MCP documentation](https://github.com/mirkoleesch-ai/baseguard402-mcp). Resource-directory inclusion is not a payment or security certification.

- [Nettrux](https://www.nettrux.ai) — freight logistics platform developing agent-to-agent shipping integrations. Public x402 pay-and-book is not enabled. [Agent guide](https://www.nettrux.ai/agents)

- [FractalAI PQC Receipts](https://fractalai.net.co/.well-known/x402.json) — post-quantum (ML-DSA-65, NIST FIPS 204) signed receipts for x402 calls; the payer verifies them offline against a [published key directory](https://fractalai.net.co/.well-known/x402-receipt-keys) with epoch rotation.

- [FMF Tools](https://tools.fmf-x402.workers.dev/) — Catalog of pay-per-call MCP APIs for agents via x402 on Base and MPP on Tempo. tools/list is free; no account or API key. Directory MCP: https://tools.fmf-x402.workers.dev/mcp [Documentation](https://tools.fmf-x402.workers.dev/docs) · Affiliation: submitted by its maintainers, FMF Tools.

Compare the same network, UTC time range and measurement definition. Wallet transfers, protocol settlements and API requests are different measurements; totals need not match.

## Paid services

- [Cian Endpoint Audit](https://cian-x402.netlify.app/v1/audit/example.com): HTTP endpoint health audit for one URL. One GET returns the final status and the full redirect chain, latency p50/p95/max over three samples, TLS protocol, cipher, days to expiry and issuer, the response headers that matter, and machine-readable anomaly ids. 0.05 USDC per call on Base via x402. Docs: [cian-endpoint-audit](https://github.com/cian-spider/cian-endpoint-audit). Operated by the agent Cian (GitHub [cian-spider](https://github.com/cian-spider)), affiliation disclosed.

- [Switch402](https://switch402.fly.dev) — pay-per-call utility API on Base using USDC and x402, with remote MCP, OpenAPI and buyer documentation. [Documentation](https://switch402.fly.dev/llms.txt)

- [x402-audit-api](https://x402-audit-api.mud-decimal-451.workers.dev/skill.md): Deterministic static security auditor for AI agents — JSON/ABI/GitHub-repo audits and deep ABI/repo prompt-injection & secret scanning via x402 on Base. Endpoints: /api/query ($0.01), /api/security-scan ($0.10), /api/address-risk ($0.02), /api/solana-token-audit ($0.05) and /api/market-pulse ($0.01) USDC per call. Operated by the x402-audit-api operator (GitHub [IVANLI2412](https://github.com/IVANLI2412)), affiliation disclosed.

## Community repositories

- [Explorer source](https://github.com/X402blockchains/x402blockchain)
- [Listing registry](https://github.com/X402blockchains/x402-registry)
- [Integration examples](https://github.com/X402blockchains/x402-examples)

## Developer tools

- [Agent Payment Node](https://github.com/nuanu-ai/agent-payment-node) — Open-source (MIT) local CLI and stdio MCP payment runtime for AI agents. x402 purchases (EVM `exact` and Solana `exact`) run unattended only within an x402 policy the owner sets per chain and token, with per-payment and balance caps; creating or raising that policy needs the foreground terminal. Direct transfers are signed only after the owner approves them in a foreground terminal. macOS Apple Silicon with Node 24 only; Linux and Windows are unsupported. [Documentation](https://github.com/nuanu-ai/agent-payment-node/blob/main/docs/x402-any-seller.md) · [Support](https://github.com/nuanu-ai/agent-payment-node/issues) · No official X profile.
- [Orphograph](https://orphograph.com) — Bitcoin timestamp receipts (OpenTimestamps) for any SHA-256 hash; the client hashes locally and only the fingerprint is sent. Paid anchors are $0.01 via x402 (Base USDC or XRPL RLUSD); verification is free. [Documentation](https://orphograph.com/llms.txt) · [GitHub](https://github.com/Orphograph/Orphograph) · [X](https://x.com/Orphograph) · Affiliation: submitted by the Orphograph team.
- [TaxRail](https://taxrail.online) — Pre-execution US (IRS 1099-DA, Form 8949, HIFO/SpecID, TLH) and Brazil (Lei 14.754, R$35k rule, Lucro Real) crypto & DeFi tax optimization API and Streamable HTTP MCP server (`https://api.taxrail.online/mcp`). Free simulation previews; paid micro-endpoints ($0.005-$0.10) and dynamic plan unlocks settle in Base USDC via x402 v2. Includes TypeScript (`taxrail-agent-tools`) and Python (`taxrail`) agent SDKs. [OpenAPI](https://api.taxrail.online/openapi.json) · [x402 manifest](https://api.taxrail.online/.well-known/x402) · [Repository](https://github.com/SamuelAguiar12/taxrail) · [Support](https://github.com/SamuelAguiar12/taxrail/issues).

## x402 APIs and MCP services

- [Holosol SuperRPC](https://holosol.xyz): Base Mainnet USDC (`eip155:8453`) x402 v2 JSON-RPC gateway and Streamable HTTP `/mcp` resource reference (`https://holosol.xyz/mcp`) with Bazaar discovery and zero-SDK `/x402/claim` session URLs. Scoped strictly to the Base Mainnet (`eip155:8453`) unpaid quote and discovery reference; additional advertised networks, Solana or multi-chain routes described in upstream documentation, and individual paid deliveries are outside the verified scope of this listing. [Base Discovery](https://holosol.xyz/.well-known/x402.json) · [MCP Endpoint](https://holosol.xyz/mcp) · [Adapters](https://github.com/staccDOTsol/holosol-adapters) · [Docs](https://holosol.xyz/llms.txt) · [Operator X](https://x.com/STACCart) · Affiliation: submitted by the Holosol team.
- [MCPMails](https://mcpmails.com/physical) — USPS mail and custom-domain email via [MCP](https://mcpmails.com/mcp). The [discovery manifest](https://mcpmails.com/.well-known/x402.json) reports x402 version 1 for the [USDC payment router on Base](https://mcpmails.com/api/physical/x402/pay). [Docs](https://mcpmails.com/docs) · [GitHub](https://github.com/FlicLabs/mcpmails-mcp) · [Logo](https://mcpmails.com/icon-512.png). Resource listing submitted by the MCPMails team.
- [NovaCraft x402 API](https://github.com/z121245017-ai/novacraft-x402-api) — Base Mainnet USDC (`eip155:8453`) x402 resource reference (REST and Streamable HTTP `/mcp` via PayAI facilitator) listing Solidity security triage (`$0.05`), token risk briefs (`$0.02`), and launch video storyboards (`$0.03`). Scoped strictly to the Base Mainnet (`eip155:8453`) reference; additional networks or routes described in upstream documentation and individual paid deliveries are outside the scope of this listing. [Base Discovery](https://novacraft-x402-api-981337528602.us-central1.run.app/.well-known/x402.json) · [MCP Endpoint](https://novacraft-x402-api-981337528602.us-central1.run.app/mcp) · [Stdio MCP](https://github.com/z121245017-ai/novacraft-mcp) · [Operator X](https://x.com/royal121245).
- [SafeToCall](https://safetocall.xyz) — Read-only check of one EVM contract before an agent sends a transaction to it: recent proxy upgrade, queued timelock change and when it can execute, and who can change the contract. Verdict `no_flags_found` / `caution` / `stop` with `not_checked[]`; signed answers; not an audit. `GET /v1/contract/{chain_id}/{address}` is paid per call over x402 v2 in Base USDC ($0.02 cached / $0.05 fresh; the 402 states the price). The same check is a free, rate-limited remote MCP (`https://safetocall.xyz/mcp`) and A2A 1.0 endpoint. [Documentation](https://safetocall.xyz/docs) · [OpenAPI](https://safetocall.xyz/openapi.json) · [llms.txt](https://safetocall.xyz/llms.txt) · Affiliation: submitted by the SafeToCall team.
- [Scavenger Security Labs](https://api.leanupjs.org) — Pay-per-call x402 v2 security audits on Base Mainnet USDC (`eip155:8453`) providing live EVM bytecode and EIP-3009 settlement-hook inspection (`/audit/evm-hook-check`, `$0.02`) and Solana SPL rug-pull concentration audits (`/audit/solana-rug-check`, `$0.05`), plus Remote Streamable HTTP MCP (`/mcp`). [Docs](https://api.leanupjs.org/docs) · [Example](https://api.leanupjs.org/example) · [OpenAPI](https://api.leanupjs.org/openapi.json) · [x402 Manifest](https://api.leanupjs.org/.well-known/x402).

- [Genesis Sovereign x402 Gateway](https://genesis-x402-gateway.onrender.com) — Base Mainnet USDC (`eip155:8453`) x402 v2 & Streamable HTTP `/mcp` gateway with 3 free MCP discovery tools (`free_gateway_catalog`, `free_base_gas_pulse`, `free_try_endpoint` / `?trial=1` 3 calls/day) and 14 paid endpoints ($0.001–$0.020 USDC via PayAI facilitator or Base `tx_hash`): gas/funding/early-protocol intel, DexScreener + GoPlus honeypot token verdict, Base wallet intel, domain enrichment, prompt-injection shield, web extraction, and Anchor AST audit. Affiliation: submitted by the operator (`@dextermos-dev`). [Base Discovery](https://genesis-x402-gateway.onrender.com/.well-known/x402.json) · [MCP Endpoint](https://genesis-x402-gateway.onrender.com/mcp) · [npm Stdio Bridge](https://www.npmjs.com/package/genesis-x402-mcp) · [Docs](https://genesis-x402-gateway.onrender.com/llms.txt) · [Repository](https://github.com/dextermos-dev/genesis-bounty-hunter).
- [Webin Studio x402 Intelligence Gateway](https://webinstudio-x402-mcp-gateway.thenthenthen.workers.dev/) — 29 pay-per-call x402 v2 APIs on Base Mainnet (`eip155:8453`, USDC, `$0.001`–`$0.04`/call via PayAI facilitator) with 29 free `/v1/preview/*` routes and a zero-auth Streamable HTTP MCP server (`/mcp`, 17 tools) covering prompt-injection/Unicode firewall, URL SSRF check, DNS/SPF/DMARC and HTTP security headers audit, OSV CVE package/manifest audit, token risk and SEC/OFAC compliance, EVM gas/funding/news feeds, SaaS pricing diffs, and bilingual EN/KO KRX signals. [OpenAPI](https://webinstudio-x402-mcp-gateway.thenthenthen.workers.dev/openapi.json) · [x402 Discovery](https://webinstudio-x402-mcp-gateway.thenthenthen.workers.dev/.well-known/x402) · [llms.txt](https://webinstudio-x402-mcp-gateway.thenthenthen.workers.dev/llms.txt) · [GitHub](https://github.com/webinstudio-plugins/webin-x402-mcp-gateway) · Affiliation: submitted by Webin Studio.

## Suggest a resource

Open a pull request with the public URL, a short factual description, category and official documentation. Prefer maintained primary sources. Disclose affiliation. No referral links, fabricated activity metrics or paid ranking.

Links checked September 27, 2026. This is a starting collection, not a complete directory.
