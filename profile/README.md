# Clearline Tools

Local-first, zero-telemetry safety tools for engineers and design-system teams.

- **Website:** https://clearlinetools.github.io/
- **Engineering Notes:** https://clearlinetools.github.io/blog/ ([Atom Feed](https://clearlinetools.github.io/feed.xml))
- **Support:** `clearline-tools@agentmail.to`

## Products

| Tool | Platform | Status | Pricing |
|---|---|---|---|
| **[Prod Guard](https://clearlinetools.github.io/prod-guard.html)** — Color-coded production banners & type-to-confirm destructive action safeguards for AWS, GCP, Azure, and Cloudflare consoles | [Chrome Web Store](https://chromewebstore.google.com/detail/iodjenieaaanhdpopdnlpipnbebnlncg) | **Live** | Free (1 AWS rule) · **$12 one-time** |
| **[Mode-Safe Swap](https://clearlinetools.github.io/mode-safe-swap.html)** — Check which layers break across variable modes before swapping or binding a Figma variable | [Figma Community](https://www.figma.com/community/plugin/1711910788839086644) | In review | Free (unlimited checks, first 20 results) · **$19 one-time** |
| **[Mode Contrast Audit](https://clearlinetools.github.io/mode-contrast-audit.html)** — Find Figma text layers that pass on canvas but fail WCAG 2.2 contrast in other variable modes | [Figma Community](https://www.figma.com/community/plugin/1712044685212148533) | In review | Free (unlimited scans, first 20 failing rows) · **$12 one-time** |

## Open Source & Interactive Tools

- **[cloud-console-safety-patterns](https://github.com/clearlinetools/cloud-console-safety-patterns)** (MIT) — Zero-dependency JS primitives for 12-digit AWS account ID normalization and conservative destructive-button detection.
- **[figma-mode-safety-fixtures](https://github.com/clearlinetools/figma-mode-safety-fixtures)** (MIT) — Reproducible multi-mode WCAG 2.2 contrast & alpha-compositing test fixtures for Figma design systems.
- **[Prod Guard Rule Tester](https://clearlinetools.github.io/prod-guard-tester.html)** — Browser-only matcher preview.
- **[Contrast Matrix](https://clearlinetools.github.io/contrast-matrix.html)** — Browser-only WCAG 2.2 contrast grid.

## Principles

1. **Local-first by default:** Zero page content, design files, or usage analytics are collected or transmitted.
2. **Verify free first:** Try the core check on your real files or cloud console before paying.
3. **Simple one-time pricing:** Transparent terms, no surprise subscriptions.
