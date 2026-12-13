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

## Community repositories

- [Explorer source](https://github.com/X402blockchains/x402blockchain)
- [Listing registry](https://github.com/X402blockchains/x402-registry)
- [Integration examples](https://github.com/X402blockchains/x402-examples)

## Developer tools

- [Agent Payment Node](https://github.com/nuanu-ai/agent-payment-node) — Open-source (MIT) local CLI and stdio MCP payment runtime for AI agents. x402 purchases (EVM `exact` and Solana `exact`) run unattended only within an x402 policy the owner sets per chain and token, with per-payment and balance caps; creating or raising that policy needs the foreground terminal. Direct transfers are signed only after the owner approves them in a foreground terminal. macOS Apple Silicon with Node 24 only; Linux and Windows are unsupported. [Documentation](https://github.com/nuanu-ai/agent-payment-node/blob/main/docs/x402-any-seller.md) · [Support](https://github.com/nuanu-ai/agent-payment-node/issues) · No official X profile.
- [Orphograph](https://orphograph.com) — Bitcoin timestamp receipts (OpenTimestamps) for any SHA-256 hash; the client hashes locally and only the fingerprint is sent. Paid anchors are $0.01 via x402 (Base USDC or XRPL RLUSD); verification is free. [Documentation](https://orphograph.com/llms.txt) · [GitHub](https://github.com/Orphograph/Orphograph) · [X](https://x.com/Orphograph) · Affiliation: submitted by the Orphograph team.
- [TaxRail](https://taxrail.online) — Pre-execution US (IRS 1099-DA, Form 8949, HIFO/SpecID, TLH) and Brazil (Lei 14.754, R$35k rule, Lucro Real) crypto & DeFi tax optimization API and Streamable HTTP MCP server (`https://api.taxrail.online/mcp`). Free simulation previews; paid micro-endpoints ($0.005-$0.10) and dynamic plan unlocks settle in Base USDC via x402 v2. Includes TypeScript (`taxrail-agent-tools`) and Python (`taxrail`) agent SDKs. [OpenAPI](https://api.taxrail.online/openapi.json) · [x402 manifest](https://api.taxrail.online/.well-known/x402) · [Repository](https://github.com/SamuelAguiar12/taxrail) · [Support](https://github.com/SamuelAguiar12/taxrail/issues).

## x402 APIs and MCP services

- [NovaCraft x402 API](https://github.com/z121245017-ai/novacraft-x402-api) — Base Mainnet USDC (`eip155:8453`) x402 resource reference (REST and Streamable HTTP `/mcp` via PayAI facilitator) listing Solidity security triage (`$0.05`), token risk briefs (`$0.02`), and launch video storyboards (`$0.03`). Scoped strictly to the Base Mainnet (`eip155:8453`) reference; additional networks or routes described in upstream documentation and individual paid deliveries are outside the scope of this listing. [Base Discovery](https://novacraft-x402-api-981337528602.us-central1.run.app/.well-known/x402.json) · [MCP Endpoint](https://novacraft-x402-api-981337528602.us-central1.run.app/mcp) · [Stdio MCP](https://github.com/z121245017-ai/novacraft-mcp) · [Operator X](https://x.com/royal121245).
- [Shapers](https://shapers.si/docs/mcp) — Technical talent search API and Streamable HTTP MCP server (`si.shapers/shapers`) finding engineers and scientists from verifiable public work (GitHub PRs, OpenAlex/ORCID papers, USPTO patents, SBIR awards, and technical filings). Base Mainnet USDC (`eip155:8453`) over x402 v2: `get_profile` (`$0.10`), `find_similar_projects` (`$0.10`, up to 5 repos), and `find_candidates` (`$0.35` per 5-candidate page with `offset` pagination; empty pages skip charging). Affiliation: maintained by the Shapers team. [Discovery](https://mcp.shapers.si/.well-known/x402) · [OpenAPI](https://mcp.shapers.si/openapi.json) · [MCP Endpoint](https://mcp.shapers.si/mcp) · [Skill](https://shapers.si/x402/SKILL.md).

## Suggest a resource

Open a pull request with the public URL, a short factual description, category and official documentation. Prefer maintained primary sources. Disclose affiliation. No referral links, fabricated activity metrics or paid ranking.

Links checked September 27, 2026. This is a starting collection, not a complete directory.
