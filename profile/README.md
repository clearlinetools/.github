# Clearline Tools

Small checks that run on your own machine: in CI, as a pre-commit hook, on the command line, or in a browser tab that works offline. Nothing you check is uploaded.

- **Website:** https://clearlinetools.github.io/
- **Engineering notes:** https://clearlinetools.github.io/blog/ ([Atom feed](https://clearlinetools.github.io/feed.xml))
- **Support:** `clearline-tools@agentmail.to`

## Three MIT checks: CLI, GitHub Action, pre-commit hook and offline browser checker

| | [gha-input-check](https://github.com/clearlinetools/gha-input-check) | [wheel-isa-check](https://github.com/clearlinetools/wheel-isa-check) | [checkout-script-check](https://github.com/clearlinetools/checkout-script-check) |
|---|---|---|---|
| **Latest tag** | `v0.4.0` | `v0.4.0` | `v0.3.0` |
| **Finds** | `with:` inputs that an action or reusable workflow does not declare, and required inputs that are not passed. Since v0.4.0, the same two mismatches for the `secrets:` names a job passes to a reusable workflow | Linux Python wheels with CPU-specific code and no runtime check, which crash with `SIGILL` on older CPUs: AVX, AVX2 and AVX-512 on x86-64, and LSE, DotProd, I8MM, BF16 and SVE on aarch64 (ARM64) | Unapproved scripts, missing SRI, weak CSP and header or script changes on a payment page (PCI DSS v4.0.1 6.4.3 and 11.6.1) |
| **New in this tag** | The `secrets:` comparison with `on.workflow_call.secrets`, for local and remote reusable workflows. `secrets: inherit` is skipped, names are compared ignoring case, and only names and line numbers are reported. `check-secrets: "false"` or `--no-secrets` gives the v0.3.x result | The aarch64 (ARM64) check. x86-64 results are unchanged | Which script loaded each script, read from the `_initiator` data in a Chrome DevTools HAR export, and the audit inventory CSV (`--csv-inventory`) |
| **Input** | `.github/workflows` | `.whl` or `.so` files | A HAR capture or saved HTML, an allowlist and an approved baseline |
| **GitHub Action** | `uses: clearlinetools/gha-input-check@v0.4.0` | `uses: clearlinetools/wheel-isa-check@v0.4.0` | `uses: clearlinetools/checkout-script-check@v0.3.0` |
| **pre-commit hook** | `gha-input-check` at `rev: v0.4.0`. Needs network access. [Setup](https://github.com/clearlinetools/gha-input-check#pre-commit) | `wheel-isa-check` for staged `.whl` and `.so` files, and the manual-stage `wheel-isa-check-dist` for `dist/`, at `rev: v0.4.0`. [Setup](https://github.com/clearlinetools/wheel-isa-check#pre-commit) | `checkout-script-check` at `rev: v0.3.0`. Name the capture in `args`. [Setup](https://github.com/clearlinetools/checkout-script-check#pre-commit) |
| **Run locally** | `python3 gha_input_check.py .github/workflows` | `python3 wheel_isa_check.py dist/` | `python3 checkout_script_check.py current.har --baseline approved.har` |
| **Dependencies** | Python 3.9+, PyYAML | Python 3.9+, standard library only | Python 3.9+, standard library only |
| **Reports** | Text, JSON, SARIF 2.1.0 | Text, JSON, SARIF 2.1.0 | Text, JSON, two CSV inventories, SARIF 2.1.0, HTML and Markdown evidence reports |
| **Measured on** | One pinned commit from each of 81 public repositories, 8,180 calls. Recorded with v0.3.0, inputs only | 77 PyPI wheels: 43 x86-64 and 34 aarch64, 860 binaries | 61 synthetic checkout scenarios recorded in headless Chromium: pages we wrote and served locally, no real shop |
| **Result** | 16 input mismatches in 10 repositories. No workflow was run. Tool errors went from 368 in v0.2.0 to 13. On the same files v0.4.0 gives the same input counts and reports 2 calls in the secrets comparison, both in one repository whose pinned 2023 commit calls a workflow at `@main` | x86-64 main set of 30, run under QEMU: 20 of 20 crashing wheels reported with `--fail-on-warning`, 0 of 10 working wheels reported. aarch64: 34 wheels scanned and not run, none reported | 40 scenarios with a planted change reported with the 82 expected findings, 19 clean controls with no finding, 2 documented limits (frame cases) missed |
| **Public benchmark data** | [benchmarks/corpus-81](https://github.com/clearlinetools/gha-input-check/tree/main/benchmarks/corpus-81): manifest, SHA-256 and one script that re-runs the measurement | [benchmarks/corpus-77](https://github.com/clearlinetools/wheel-isa-check/tree/main/benchmarks/corpus-77): manifest, SHA-256 and one script that re-runs the static check | [benchmarks/corpus-61](https://github.com/clearlinetools/checkout-script-check/tree/main/benchmarks/corpus-61): 104 HAR files, expected results and one script that re-runs all 61 offline. The [30-capture benchmark](https://github.com/clearlinetools/clearlinetools.github.io/tree/main/benchmarks/checkout-script-check) is a separate, earlier test |
| **Free browser checker** | [Check workflow inputs](https://clearlinetools.github.io/gha-contract-guard-lab.html) | [Inspect a wheel](https://clearlinetools.github.io/wheel-native-abi-guard-lab.html) | [Inspect a HAR](https://clearlinetools.github.io/checkout-script-pack-lab.html) |
| **Background** | [Seven input pitfalls](https://clearlinetools.github.io/blog/gha-reusable-workflow-input-pitfalls.html) | [Why CPUID or IFUNC is not proof](https://clearlinetools.github.io/blog/python-wheel-cpuid-ifunc-pitfalls.html) | [Tracing dynamic script injection in a HAR](https://clearlinetools.github.io/blog/pci-6-4-3-dynamic-script-initiator-har.html) and [the 30-capture HAR test](https://clearlinetools.github.io/blog/pci-6-4-3-har-script-audit.html) |

The browser checkers run in one tab, keep working with the network off, and block outgoing requests with `connect-src 'none'`. Each repository's README lists what its check cannot see. These are static checks: none of them runs your workflow, imports your wheel or decides PCI DSS compliance. The aarch64 result is a count of alerts on 34 wheels, not a measured crash-free rate. The 61 checkout scenarios show that the check gives the recorded output on those captures, not a detection rate. The corpus-81 script has no record for v0.4.0 and prints its counts without comparing them, so pass `--tool-ref v0.3.0` to compare with the record. A HAR without `_initiator`, such as one recorded by Playwright, lists the loader as not recorded.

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
