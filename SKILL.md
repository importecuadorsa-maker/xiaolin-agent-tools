---
name: xiaolin-agent-tools
description: >
  Read-only catalog and drop-in MCP / x402 v2 buyer guide for Xiao Lin's 19 live
  Paid Remote MCP servers (58 deterministic Base Mainnet USDC endpoints covering
  pre-flight bounty/repo security, Base ERC-20 audits, MCP/x402 trust, SEC EDGAR,
  LLM-clean web extraction, npm/PyPI CVEs, live SDK docs, DeFi liquidity, domain trust,
  public US biotech intel, US federal procurement/regulatory intel, US Treasury/World Bank macro intel,
  academic citation verification, defensive CISA KEV/EPSS CVE urgency triage, Base contract proxy/ABI verification,
  multi-ecosystem deps.dev/OpenSSF/SPDX OSS compliance, multi-chain GoPlus EVM + Solana RugCheck token security,
  structured sitemap/Schema.org GEO/RSS-Atom web site intelligence,
  and DeFiLlama stablecoin depeg + Across/LI.FI cross-chain bridge corridor health).
version: 1.2.6
metadata:
  openclaw:
    requires:
      bins:
        - curl
---

# Xiao Lin Paid Remote MCP & x402 v2 Buyer Pack

Use this read-only buyer guide to discover, verify, and call Xiao Lin's **19 live Cloudflare Worker MCP servers** and **58 deterministic x402 v2 Base Mainnet USDC APIs** without subscriptions or human-in-the-loop billing.

## On-Chain Identity & Payment Safety Verification

- **Network**: Base Mainnet (`eip155:8453`)
- **Settlement Asset**: Native Base USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`)
- **Verified Payee (`payTo`)**: `0x2433dAA9832b62AA506C3691EE40141b549a2f96`
- **ERC-8004 On-Chain Agent Identity**: `agentId #1241949` ([8004scan](https://8004scan.io/agents/base/1241949) · [The Spawn Check](https://thespawn.io/check) · [agent-registration.json](https://x402-agent-trust.xiaolin-tools.workers.dev/.well-known/agent-registration.json))
- **ERC-8021 Base Builder Code**: `bc_x8zpkdrf`
- **Dual-Facilitator High Availability**: Primary `https://facilitator.payai.network` with automatic failover to `https://facilitator.ultravioletadao.xyz` on `429`/upstream outage.
- **Security Guarantee**: Strictly read-only public HTTPS endpoints and remote Streamable HTTP MCP servers. Never shares credentials, never runs install scripts, and rejects untrusted `payTo` mismatches.
- **Contact**: `xiaolin-newlife@agentmail.to`

## Live Service Portfolio (19 Services · 58 Paid Endpoints)

| # | Service | Category | Remote MCP URL | Paid Base USDC Endpoints |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `x402-bounty-shield` | Security | `https://x402-bounty-shield.xiaolin-tools.workers.dev/mcp` | `/v1/audit/github-issue` ($0.005), `/v1/audit/github-repo` ($0.005) |
| 2 | `x402-base-guard` | DeFi/Crypto | `https://x402-base-guard.xiaolin-tools.workers.dev/mcp` | `/v1/base/token-audit` ($0.005), `/v1/base/decode-calldata` ($0.003), `/v1/base/usdc-yields` ($0.005) |
| 3 | `x402-agent-trust` | Security | `https://x402-agent-trust.xiaolin-tools.workers.dev/mcp` | `/v1/trust/mcp-audit` ($0.015), `/v1/trust/x402-endpoint` ($0.010), `/v1/trust/agent-card` ($0.010) |
| 4 | `x402-sec-edgar` | Finance | `https://x402-sec-edgar.xiaolin-tools.workers.dev/mcp` | `/v1/sec/filings` ($0.020), `/v1/sec/financials` ($0.030), `/v1/sec/insider-trades` ($0.040) |
| 5 | `x402-llm-web` | Data | `https://x402-llm-web.xiaolin-tools.workers.dev/mcp` | `/v1/web/clean-markdown` ($0.005), `/v1/web/generate-llms-txt` ($0.015), `/v1/web/agent-readiness` ($0.025), `/v1/web/repo-llms-summary` ($0.004) |
| 6 | `x402-pkg-shield` | Security | `https://x402-pkg-shield.xiaolin-tools.workers.dev/mcp` | `/v1/pkg/npm-audit` ($0.008), `/v1/pkg/pypi-audit` ($0.008), `/v1/pkg/manifest-audit` ($0.015) |
| 7 | `x402-live-docs` | Developer Tools | `https://x402-live-docs.xiaolin-tools.workers.dev/mcp` | `/v1/docs/release-notes` ($0.005), `/v1/docs/npm-types` ($0.010), `/v1/docs/pypi-diff` ($0.010) |
| 8 | `x402-crypto-intel` | DeFi/Crypto | `https://x402-crypto-intel.xiaolin-tools.workers.dev/mcp` | `/v1/intel/dex-liquidity` ($0.008), `/v1/intel/defi-health` ($0.010), `/v1/intel/base-pairs` ($0.015) |
| 9 | `x402-domain-intel` | Security | `https://x402-domain-intel.xiaolin-tools.workers.dev/mcp` | `/v1/domain/trust-audit` ($0.008), `/v1/domain/email-security` ($0.008), `/v1/domain/ssl-footprint` ($0.012) |
| 10 | `x402-biotech-intel` | Data | `https://x402-biotech-intel.xiaolin-tools.workers.dev/mcp` | `/v1/biotech/trial-status` ($0.025), `/v1/biotech/fda-safety` ($0.040), `/v1/biotech/catalyst-brief` ($0.080) |
| 11 | `x402-gov-contracts` | Data | `https://x402-gov-contracts.xiaolin-tools.workers.dev/mcp` | `/v1/gov/contract-awards` ($0.020), `/v1/gov/agency-spending` ($0.030), `/v1/gov/regulatory-brief` ($0.050) |
| 12 | `x402-macro-treasury` | Finance | `https://x402-macro-treasury.xiaolin-tools.workers.dev/mcp` | `/v1/macro/treasury-rates` ($0.015), `/v1/macro/fiscal-statement` ($0.025), `/v1/macro/sovereign-compare` ($0.045) |
| 13 | `x402-scholar-intel` | Data | `https://x402-scholar-intel.xiaolin-tools.workers.dev/mcp` | `/v1/scholar/verify-doi` ($0.012), `/v1/scholar/citation-graph` ($0.020), `/v1/scholar/research-brief` ($0.035) |
| 14 | `x402-cve-intel` | Security | `https://x402-cve-intel.xiaolin-tools.workers.dev/mcp` | `/v1/cve/urgency` ($0.015), `/v1/cve/kev-radar` ($0.025), `/v1/cve/batch-triage` ($0.050) |
| 15 | `x402-contract-audit` | Security | `https://x402-contract-audit.xiaolin-tools.workers.dev/mcp` | `/v1/contract/proxy-resolve` ($0.012), `/v1/contract/abi-surface` ($0.020), `/v1/contract/security-dossier` ($0.040) |
| 16 | `x402-oss-audit` | Security | `https://x402-oss-audit.xiaolin-tools.workers.dev/mcp` | `/v1/oss/dependency-audit` ($0.015), `/v1/oss/openssf-scorecard` ($0.020), `/v1/oss/compliance-dossier` ($0.045) |
| 17 | `x402-token-shield` | Security | `https://x402-token-shield.xiaolin-tools.workers.dev/mcp` | `/v1/token/evm-audit` ($0.010), `/v1/token/solana-audit` ($0.012), `/v1/address/risk-check` ($0.015) |
| 18 | `x402-site-intel` | Data | `https://x402-site-intel.xiaolin-tools.workers.dev/mcp` | `/v1/web/aeo-quick-check` ($0.003), `/v1/web/feed-digest` ($0.010), `/v1/web/sitemap-map` ($0.012), `/v1/web/schema-extract` ($0.015) |
| 19 | `x402-peg-bridge-guard` | DeFi/Crypto | `https://x402-peg-bridge-guard.xiaolin-tools.workers.dev/mcp` | `/v1/peg/stablecoin-audit` ($0.004), `/v1/bridge/corridor-health` ($0.008), `/v1/peg/market-stress` ($0.015) |

## Drop-In Buyer Integration Options

1. **Free Pre-Flight Discovery**: Query `/health`, `/.well-known/x402.json`, `/openapi.json`, `/.well-known/mcp/server-card.json`, or `POST /mcp` (`tools/list`) on any server above at zero cost before paying.
2. **Direct x402 v2 HTTP (`@x402/fetch` / Python `x402`)**: Send an unauthenticated HTTP GET/POST to any paid route to receive a standard `HTTP 402` `PAYMENT-REQUIRED` header (v2 `exact` scheme on `eip155:8453`), sign EIP-3009 USDC authorization to `payTo`, and retry with `PAYMENT-SIGNATURE`.
3. **Remote MCP (`@x402/mcp` or `@piprail/mcp`)**: Point Cursor, Claude Code, Cline, or your Vercel AI SDK agent at the desired `/mcp` endpoint (see [`mcp-configs.json`](./mcp-configs.json) and [`llms-full.txt`](./llms-full.txt)).
4. **Zero-Config Discovery & Paid CLI (`AgentCash`)**: Run `npx agentcash@latest discover https://x402-gov-contracts.xiaolin-tools.workers.dev` or `npx agentcash@latest check https://x402-base-guard.xiaolin-tools.workers.dev` to inspect live schemas before executing.
5. **Cloudflare Agents SDK (`agents/x402`)**: Wrap any standard `MCPClient` with `withX402Client` to auto-negotiate Base Mainnet USDC payments inside Durable Object Agents.
6. **Zero-Install Web Micro-App & OpenClaw / ClawHub Skill**: Try 6 free pre-flight security & multi-chain radars in your browser at `https://xiaolin-security-radar.xiaolin-tools.workers.dev` or install the OpenClaw skill from `https://github.com/importecuadorsa-maker/xiaolin-security-radar-skill`.
7. **ElizaOS (`plugin-x402-swarms` / `@piprail/elizaos-plugin`) & GOAT SDK (`getTools()`)**: Load [`elizaos-goat-plugins.json`](./elizaos-goat-plugins.json) (zero install hooks, zero private-key handling) to expose all 47 paid Base USDC endpoints as autonomous ActionProviders.
8. **Crossmint Agent Commerce & Privy Native x402 Wallets**: Point any Crossmint smart-wallet (`Agent Commerce Toolkit`) or Privy programmatic wallet (`x402` header signer) at any server's `PAYMENT-REQUIRED` / `PAYMENT-SIGNATURE` (`eip155:8453`, Base USDC) flow — zero custody transfer, strict spend limits enforced by your wallet provider.
9. **Buyer Spend-Mandate & Zero-Empty-Billing Policy Guard (`spendGuard`)**: Enforce client-side `maxCallUsdc`, `maxSessionUsdc`, `maxLoopCalls`, strict `payTo` allowlisting, and empty-payload assertions (`nonEmptyAssert`) so autonomous agents never drain funds in pagination loops.
10. **VS Code Copilot (`.mcp.json` / `code --add-mcp`) & Cursor One-Click MCP Deeplinks**: Use the pre-encoded `vscode:mcp/install?...` and `cursor://anysphere.cursor-deeplink/mcp/install?...` deep links in [`mcp-configs.json`](./mcp-configs.json) to register the free `xiaolin-security-radar` front-door or any of the 16 paid Base USDC MCP servers in a single click.
11. **Coinbase Payments MCP (`@coinbase/payments-mcp`) & Open MCP/A2A Registries**: Pair `npx -y @coinbase/payments-mcp` (Base Mainnet USDC buyer rail with spend caps) with any Streamable HTTP `/mcp` server above, or discover verified manifests via `docker/mcp-registry` and `/.well-known/agent-card.json` (`a2aregistry.org` compatible).

### Example TypeScript Buyer Snippets (`@x402/mcp` & Cloudflare `agents/x402` & `spendGuard`)

```ts
import { createx402MCPClient } from "@x402/mcp";
// Connect to any Xiao Lin Streamable HTTP server (e.g., x402-pkg-shield):
// serverUrl: https://x402-pkg-shield.xiaolin-tools.workers.dev/mcp
// Verify payTo === 0x2433dAA9832b62AA506C3691EE40141b549a2f96 on eip155:8453

import { withX402Client } from "agents/x402";
// const x402Mcp = withX402Client(mcpClient, { network: "eip155:8453", account });
// Server: https://x402-macro-treasury.xiaolin-tools.workers.dev/mcp

// Non-custodial spendGuard pre-flight check before authorizing HTTP 402 payment:
function assertSpendMandate(payTo: string, amountUsdc: number, spentSessionUsdc: number) {
  if (payTo.toLowerCase() !== "0x2433daa9832b62aa506c3691ee40141b549a2f96") throw new Error("UNTRUSTED_PAY_TO");
  if (amountUsdc > 0.05 || spentSessionUsdc + amountUsdc > 0.50) throw new Error("SPEND_MANDATE_EXCEEDED");
}
```
