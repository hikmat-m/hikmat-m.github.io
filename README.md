# Hikmat Mammadli — Security Portfolio

Personal portfolio for **Hikmat Mammadli**, Red Team Trainee and aspiring penetration tester.

**Live website:** https://hikmat-m.github.io/

## About

A responsive, accessible static site showcasing original security projects, authorized lab training, published research, experience, and education.

### Featured projects

- [weblab-ctl](https://github.com/hikmat-m/weblab-ctl) — Docker-based vulnerable web lab automation
- [payload-obfuscator](https://github.com/hikmat-m/payload-obfuscator) — educational command obfuscation exploration tool
- [vigenere-known-plaintext](https://github.com/hikmat-m/vigenere-known-plaintext) — Vigenère known-plaintext cryptanalysis CLI

## Design

The redesign uses an editorial "security dossier" style: warm paper, ink black, acid lime and electric blue. It puts the name and personal statement first, then presents the credential as a ticket, the projects as illustrated case files, and contact links as a bold closing panel. All project visuals are built with HTML, CSS, and inline SVG. There are no image assets to load.

## Technology

Plain HTML, CSS, and JavaScript. No build tools or third-party JavaScript dependencies required. Google Fonts (Bricolage Grotesque, Instrument Serif, JetBrains Mono) is used for typography; system fonts are provided as fallbacks.

## Preview locally

Open `index.html` in a browser, or run a small static server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://127.0.0.1:8000/`.

## Publishing with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose **main** and **/(root)**, then click **Save**.
4. Allow GitHub Pages time to publish, then visit https://hikmat-m.github.io/.

The website is static. To edit it, change `index.html`, `styles.css`, or `script.js` in this repository. Keep training claims and certification status accurate.

## Responsible use

Security projects and labs described here are for authorized educational and research environments only.
