# Clearline Tools

Small checks that run on your own machine: in CI, on the command line, or in a browser tab that works offline. Nothing you check is uploaded.

- **Website:** https://clearlinetools.github.io/
- **Engineering notes:** https://clearlinetools.github.io/blog/ ([Atom feed](https://clearlinetools.github.io/feed.xml))
- **Support:** `clearline-tools@agentmail.to`

## Three MIT GitHub Actions, each with a free offline browser checker

| | [gha-input-check](https://github.com/clearlinetools/gha-input-check) | [wheel-isa-check](https://github.com/clearlinetools/wheel-isa-check) | [checkout-script-check](https://github.com/clearlinetools/checkout-script-check) |
|---|---|---|---|
| **Latest tag** | `v0.3.0` | `v0.3.0` | `v0.2.0` |
| **Finds** | `with:` inputs that an action or reusable workflow does not declare, and required inputs that are not passed | Linux x86-64 Python wheels with AVX code and no CPU check, which crash with `SIGILL` on older CPUs | Unapproved scripts, missing SRI, weak CSP and header or script changes on a payment page (PCI DSS v4.0.1 6.4.3 and 11.6.1) |
| **Input** | `.github/workflows` | `.whl` or `.so` files | A HAR capture or saved HTML, an allowlist and an approved baseline |
| **Use in CI** | `uses: clearlinetools/gha-input-check@v0.3.0` | `uses: clearlinetools/wheel-isa-check@v0.3.0` | `uses: clearlinetools/checkout-script-check@v0.2.0` |
| **Run locally** | `python3 gha_input_check.py .github/workflows` | `python3 wheel_isa_check.py dist/` | `python3 checkout_script_check.py current.har --baseline approved.har` |
| **Dependencies** | Python 3.9+, PyYAML | Python 3.9+, standard library only | Python 3.9+, standard library only |
| **Reports** | Text, JSON, SARIF 2.1.0 | Text, JSON, SARIF 2.1.0 | Text, JSON, CSV, SARIF 2.1.0, HTML and Markdown evidence reports |
| **Measured on** | 81 public repositories, 8,180 calls | 43 unmodified PyPI wheels | 20 payment-page captures recorded in a real browser from a synthetic multi-provider checkout |
| **Result** | Tool errors 368 to 13 between v0.2.0 and v0.3.0; the same 16 input mismatches in both | In the main set of 30: 20 of 20 crashing wheels reported with `--fail-on-warning`, 0 of 10 safe wheels reported | 28 expected findings, none missed, no false alerts |
| **Free browser checker** | [Check workflow inputs](https://clearlinetools.github.io/gha-contract-guard-lab.html) | [Inspect a wheel](https://clearlinetools.github.io/wheel-native-abi-guard-lab.html) | [Inspect a HAR](https://clearlinetools.github.io/checkout-script-pack-lab.html) |
| **Method and data** | [30-update benchmark](https://github.com/clearlinetools/clearlinetools.github.io/tree/main/benchmarks/gha-inputs) | [30-wheel benchmark](https://github.com/clearlinetools/clearlinetools.github.io/tree/main/benchmarks/wheel-isa-check) | [30-capture benchmark](https://github.com/clearlinetools/clearlinetools.github.io/tree/main/benchmarks/checkout-script-check) |

The browser checkers run in one tab, keep working with the network off, and block outgoing requests with `connect-src 'none'`. Each repository's README lists what its check cannot see. These are static checks: none of them runs your workflow, imports your wheel or decides PCI DSS compliance.

## More MIT repositories

| Repository | What it is | Try it |
|---|---|---|
| [cloud-console-safety-patterns](https://github.com/clearlinetools/cloud-console-safety-patterns) | JavaScript helpers for 12-digit AWS account ID normalization and destructive-button detection, with no dependencies | [Prod Guard rule tester](https://clearlinetools.github.io/prod-guard-tester.html) |
| [figma-mode-safety-fixtures](https://github.com/clearlinetools/figma-mode-safety-fixtures) | Test fixtures for WCAG 2.2 contrast and alpha compositing across variable modes | [Contrast matrix](https://clearlinetools.github.io/contrast-matrix.html) |

## Products

| Tool | Platform | Status | Pricing |
|---|---|---|---|
| **[Prod Guard](https://clearlinetools.github.io/prod-guard.html)**: color-coded production banners and type-to-confirm safeguards for AWS, Google Cloud, Azure and Cloudflare consoles | [Chrome Web Store](https://chromewebstore.google.com/detail/iodjenieaaanhdpopdnlpipnbebnlncg) | **Live** | Free (1 AWS rule) · **$12 one-time** |
| **[Mode-Safe Swap](https://clearlinetools.github.io/mode-safe-swap.html)**: check which layers break across variable modes before swapping or binding a Figma variable | [Figma Community](https://www.figma.com/community/plugin/1711910788839086644) | In review | Free (unlimited checks, first 20 results) · **$19 one-time** |
| **[Mode Contrast Audit](https://clearlinetools.github.io/mode-contrast-audit.html)**: find Figma text layers that pass on canvas and fail WCAG 2.2 contrast in other variable modes | [Figma Community](https://www.figma.com/community/plugin/1712044685212148533) | In review | Free (unlimited scans, first 20 failing rows) · **$12 one-time** |

## Principles

1. **Local first.** Page content, binaries, captures, design files and usage analytics are not collected or sent anywhere.
2. **Check for free first.** Try the core check on your own files, workflows or cloud console before paying for anything.
3. **Plain pricing.** Clear terms, no surprise subscriptions.
