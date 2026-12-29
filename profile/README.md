# Clearline Tools

Start with a file in your browser, then bring the check into your build. Clearline Tools publishes five offline browser diagnostics and three MIT Python packages with GitHub Actions, pre-commit hooks and reproducible benchmarks. [Explore the portfolio](https://clearline-tools.com/)

## CI and security checks

### gha-input-check · v0.4.0

Compare workflow inputs and reusable-workflow secret names with the definitions at the refs your workflow calls.

```sh
pip install gha-input-check
# Or run without a separate install step
uvx gha-input-check --help
```

[Offline browser lab](https://clearline-tools.com/gha-contract-guard-lab.html) · [PyPI](https://pypi.org/project/gha-input-check/) · [Repository and CI setup](https://github.com/clearlinetools/gha-input-check) · [corpus-81](https://github.com/clearlinetools/gha-input-check/tree/main/benchmarks/corpus-81) · [Comparison with actionlint & FAQ](https://clearline-tools.com/blog/gha-input-check-vs-actionlint.html)

Across 81 pinned repositories, the v0.3.0 record covers 8,180 `uses:` calls, 16 input mismatches in 10 repositories and 13 tool errors. The reproducer passes `--no-secrets` to v0.4.0 for the same inputs-only comparison.

### wheel-isa-check · v0.4.0

Inspect x86-64 and ARM64 Linux wheels (including Graviton builds) for CPU instructions that can crash on older hardware, and check the GLIBC versions they require.

```sh
pip install wheel-isa-check
# Or run without a separate install step
uvx wheel-isa-check --help
```

[Offline browser lab](https://clearline-tools.com/wheel-native-abi-guard-lab.html) · [PyPI](https://pypi.org/project/wheel-isa-check/) · [Repository and CI setup](https://github.com/clearlinetools/wheel-isa-check) · [corpus-77](https://github.com/clearlinetools/wheel-isa-check/tree/main/benchmarks/corpus-77) · [Comparison with auditwheel & FAQ](https://clearline-tools.com/blog/wheel-isa-check-vs-auditwheel.html)

The corpus contains 43 x86-64 and 34 aarch64 wheels. With `--fail-on-warning`, the checker caught 20 of 20 x86-64 wheels that crashed under QEMU and flagged 0 of 10 working controls.

### checkout-script-check · v0.3.0

Inventory scripts in a checkout capture and compare HTTP headers against an approved baseline for PCI DSS v4.0.1 requirements 6.4.3 and 11.6.1.

```sh
pip install checkout-script-check
# Or run without a separate install step
uvx checkout-script-check --help
```

[Offline browser lab](https://clearline-tools.com/checkout-script-pack-lab.html) · [PyPI](https://pypi.org/project/checkout-script-check/) · [Repository and CI setup](https://github.com/clearlinetools/checkout-script-check) · [corpus-61](https://github.com/clearlinetools/checkout-script-check/tree/main/benchmarks/corpus-61) · [Comparison with DevTools & FAQ](https://clearline-tools.com/blog/checkout-script-check-vs-devtools.html)

In 61 synthetic Chromium scenarios, 40 planted-change cases yielded 82 expected findings and 19 clean controls yielded none. The checker missed a change inside an approved cross-origin frame and an added srcdoc frame.

## More offline diagnostics

- [Android 16 KB Page Size Checker](https://clearline-tools.com/android-16kb-page-size-lab.html) — Open an APK, AAB, AAR, ZIP or .so file to inspect 64-bit ELF PT_LOAD alignment and uncompressed ZIP offsets against the 16,384-byte page requirement.
- [Offline SAML 2.0 3-Way Contract Checker](https://clearline-tools.com/saml-contract-lab.html) — Compare IdP and SP metadata XML with a SAMLResponse or HAR. Check the ACS URL, EntityID, Audience, NameIDFormat and both certificates during rotation.

## 2D game development tools (itch.io)

All three full offline editions are also available together in the **[Clearline 2D Pixel Studio Bundle ($15, save 28%)](https://itch.io/s/252114/clearline-2d-pixel-studio-bundle)**.

- [Clearline TileForge](https://clearlinetools.itch.io/tileforge) v1.0.0 — Offline auto-tileset generator and live terrain painter (47-tile Blob, Wang 16, RPG Maker A2, Godot 4 `.tres`, Tiled `.tsx`, JSON, Node.js batch CLI). Free playable browser demo · **$7 one-time** full offline edition. [Clearline Tools on itch.io](https://clearlinetools.itch.io/)
- [Clearline FXForge](https://clearlinetools.itch.io/fxforge) v1.0.0 — Offline pixel-art VFX and particle sprite-sheet studio (6 procedural effects, 16–64 px frames, PNG, animated GIF89a, Godot 4 `SpriteFrames` `.tres`, Aseprite-style JSON, Node.js batch CLI). Free playable browser demo · **$7 one-time** full offline edition.
- [Clearline UIForge](https://clearlinetools.itch.io/uiforge) v1.0.0 — Offline pixel-art 9-slice GUI, RPG Maker MV/MZ `Window.png` (192×192), button states and HP/MP bar studio (6 themes, 1×–4× PNGs, Godot 4 `StyleBoxTexture` & `Theme` `.tres`, CSS `border-image`, JSON, Node.js batch CLI). Free playable browser demo · **$7 one-time** full offline edition.

## Cloud consoles and Figma

- [Prod Guard](https://clearline-tools.com/prod-guard.html) v0.1.4 marks production consoles. One AWS rule is free. A $12 one-time license adds multiple rules and typed confirmation. [Chrome Web Store](https://chromewebstore.google.com/detail/iodjenieaaanhdpopdnlpipnbebnlncg?utm_source=clearline-tools&utm_medium=referral&utm_campaign=home) · [Browser tester](https://clearline-tools.com/prod-guard-tester.html)
- [Mode Contrast Audit](https://clearline-tools.com/mode-contrast-audit.html) (planned $12 one-time) and [Mode-Safe Swap](https://clearline-tools.com/mode-safe-swap.html) (planned $19 one-time) are in Figma review. Try the [contrast matrix](https://clearline-tools.com/contrast-matrix.html#layers) or [variable swap example](https://clearline-tools.com/mode-safe-swap.html#example).
- Supporting MIT repositories include [cloud-console-safety-patterns](https://github.com/clearlinetools/cloud-console-safety-patterns) and [figma-mode-safety-fixtures](https://github.com/clearlinetools/figma-mode-safety-fixtures).

## Follow Clearline Tools

[Website](https://clearline-tools.com/) · [itch.io](https://clearlinetools.itch.io/) · [Engineering blog](https://clearline-tools.com/blog/) · [Atom RSS](https://clearline-tools.com/feed.xml) · [Dev.to](https://dev.to/clearlinetools) · [Bluesky](https://bsky.app/profile/clearlinetools.github.io) · [Support](mailto:support@clearline-tools.com)
