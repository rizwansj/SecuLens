<div align="center">
  <img src="assets/seculens-logo.svg" alt="SecuLens Logo" width="88" height="88" />
  <h1>SecuLens</h1>
  <p><strong>Scan. Detect. Secure.</strong></p>
  <p>A self-contained, zero-dependency static security, taint-flow, and secret intelligence analyzer running directly in the browser.</p>
</div>

---

## Features

- **Multi-Pass Static Analysis Engine**
  - **Comment-Aware Scanning:** Strips single-line and block comments before rule evaluation to reduce false positives.
  - **Intra-Procedural Taint-Flow Tracking:** Traces untrusted user input from **Source → Propagate → Sink** with step-by-step trace visualization.
  - **High-Entropy Secret & Token Scanner:** Detects AWS keys (`AKIA...`), GitHub PATs (`ghp_...`), Google API keys (`AIza...`), Stripe/OpenAI keys (`sk_...`), JWTs, embedded private keys, and high Shannon entropy literals (`H ≥ 3.85`).
- **OWASP Top 10:2021 & CWE Compliance Mapping**
  - Maps findings to CWE identifiers, OWASP categories, confidence levels, and remediation guidance with visual breakdown charts.
- **Interactive Code Studio**
  - Line-numbered gutter with severity indicators and click-to-jump navigation.
  - Drag-and-drop file loading with automatic language detection.
  - One-click deterministic **Safe Fixes** (`shell=False`, `yaml.safe_load`, `SHA-256`, `.textContent`, `debug=False`) and collapsible secure pattern examples.
- **Custom Rules & Reporting**
  - Built-in rule toggle manager + persisted custom regex rule builder (`localStorage`).
  - Export reports in **Markdown**, **SARIF-lite JSON**, or **CSV**, plus session score history tracking.

## Supported Languages

| Language | Taint Tracking | Static Rules | Auto-Detect |
| :--- | :---: | :---: | :---: |
| **Python** | Yes | Yes | Yes |
| **JavaScript / TypeScript** | Yes | Yes | Yes |
| **C / C++** | Yes | Yes | Yes |
| **PHP** | Yes | Yes | Yes |
| **Java** | Yes | Yes | Yes |
| **Go** | Yes | Yes | Yes |

## Quick Start

1. **Run Locally:** Open `index.html` (or `SecuLens.html`) in any modern web browser—no build step, backend, or package installation required.
2. **Analyze Code:** Paste source code, pick a preset sample, or drag and drop a file, then click **Analyze Code** (or press `Ctrl + Enter`).
3. **GitHub Pages:** When enabled in repository settings (**Settings → Pages → GitHub Actions**), SecuLens auto-deploys from `main`.

## Repository Structure

```text
SecuLens/
├── index.html                        # Web entry point (for GitHub Pages / browsers)
├── SecuLens.html                     # Standalone application file
├── seculens.ico                      # Multi-resolution Windows icon asset
├── assets/
│   └── seculens-logo.svg             # Official SecuLens SVG monogram
├── .github/
│   └── workflows/
│       ├── deploy-pages.yml          # Auto-deploy to GitHub Pages
│       └── validate.yml              # Sync & inline JS syntax verification
├── .gitignore
├── LICENSE
└── README.md
```

## License

Released under the [MIT License](LICENSE).
