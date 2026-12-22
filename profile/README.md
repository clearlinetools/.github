# Clearline Tools

Local-first, zero-telemetry safety tools for engineers and design-system teams.

- **Website:** https://clearlinetools.github.io/
- **Engineering Notes:** https://clearlinetools.github.io/blog/ ([Atom Feed](https://clearlinetools.github.io/feed.xml))
- **Support:** `clearline-tools@agentmail.to`

## Open-Source CLIs, GitHub Actions & Offline Labs (MIT)

| Tool | Browser Lab (Offline) | CLI / GitHub Action | Benchmark |
|---|---|---|---|
| **[gha-input-check](https://github.com/clearlinetools/gha-input-check)** — Catch GitHub Actions unknown/missing inputs across remote `@ref`/`@sha` `action.yml` and `workflow_call` definitions | [GHA Input Checker](https://clearlinetools.github.io/gha-contract-guard-lab.html) | `clearlinetools/gha-input-check@v0.2.0` | [30-update benchmark](https://github.com/clearlinetools/clearlinetools.github.io/tree/main/benchmarks/gha-inputs) |
| **[wheel-isa-check](https://github.com/clearlinetools/wheel-isa-check)** — Zero-dependency Linux x86-64 `.whl` / ELF64 `.so` checker for unguarded AVX/AVX2/AVX-512 (`SIGILL` risk) and `GLIBC` mismatches | [Wheel ISA Checker](https://clearlinetools.github.io/wheel-native-abi-guard-lab.html) | `clearlinetools/wheel-isa-check@v0.2.0` | [30-wheel PyPI benchmark](https://github.com/clearlinetools/clearlinetools.github.io/tree/main/benchmarks/wheel-isa-check) |
| **[checkout-script-check](https://github.com/clearlinetools/checkout-script-check)** — Zero-dependency local HAR/HTML checker for PCI DSS v4.0.1 (6.4.3 / 11.6.1) runtime scripts, SRI, header drift, CSV & SARIF | [Checkout HAR Checker](https://clearlinetools.github.io/checkout-script-pack-lab.html) | `clearlinetools/checkout-script-check@v0.1.0` | [30-capture HAR benchmark](https://github.com/clearlinetools/clearlinetools.github.io/tree/main/benchmarks/checkout-script-check) |
| **[cloud-console-safety-patterns](https://github.com/clearlinetools/cloud-console-safety-patterns)** — Zero-dependency JS primitives for 12-digit AWS account ID normalization & destructive-button detection | [Prod Guard Rule Tester](https://clearlinetools.github.io/prod-guard-tester.html) | MIT JS primitives | — |
| **[figma-mode-safety-fixtures](https://github.com/clearlinetools/figma-mode-safety-fixtures)** — Reproducible multi-mode WCAG 2.2 contrast & alpha-compositing test fixtures | [Contrast Matrix](https://clearlinetools.github.io/contrast-matrix.html) | MIT fixtures | — |

## Products

| Tool | Platform | Status | Pricing |
|---|---|---|---|
| **[Prod Guard](https://clearlinetools.github.io/prod-guard.html)** — Color-coded production banners & type-to-confirm destructive action safeguards for AWS, GCP, Azure, and Cloudflare consoles | [Chrome Web Store](https://chromewebstore.google.com/detail/iodjenieaaanhdpopdnlpipnbebnlncg) | **Live** | Free (1 AWS rule) · **$12 one-time** |
| **[Mode-Safe Swap](https://clearlinetools.github.io/mode-safe-swap.html)** — Check which layers break across variable modes before swapping or binding a Figma variable | [Figma Community](https://www.figma.com/community/plugin/1711910788839086644) | In review | Free (unlimited checks, first 20 results) · **$19 one-time** |
| **[Mode Contrast Audit](https://clearlinetools.github.io/mode-contrast-audit.html)** — Find Figma text layers that pass on canvas but fail WCAG 2.2 contrast in other variable modes | [Figma Community](https://www.figma.com/community/plugin/1712044685212148533) | In review | Free (unlimited scans, first 20 failing rows) · **$12 one-time** |

## Principles

1. **Local-first by default:** Zero page content, binaries, design files, or usage analytics are collected or transmitted.
2. **Verify free first:** Try the core check on your real files, workflows, or cloud console before paying.
3. **Simple transparent pricing:** Clear terms, no surprise subscriptions.
