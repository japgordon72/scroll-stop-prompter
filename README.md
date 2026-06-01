# Scroll-Stop Prompter

A single-page AI prompt reference tool built for Triton Peptide Biologics Lab's social media team. Displays a curated library of scroll-stopping content prompts — organized by format and goal — in a fast, searchable UI designed for daily use when creating posts.

---

## What It Does

- Presents AI-generated content prompts organized by type (hook, carousel, reel, story, etc.)
- Dark UI with lime accent — built for the Triton brand aesthetic
- Instant reference — open, scan, copy, go
- No backend, no login, zero friction

---

## Why It Exists

Writing scroll-stopping social content for a regulated industry (research peptides) requires tight compliance framing. Generic prompt libraries don't account for research-use language requirements. This tool gives the content team compliant, high-converting prompt frameworks that are pre-approved for the brand voice.

---

## Stack

Single HTML file — no framework, no dependencies, no build step.

| Element | Choice |
|---|---|
| Typography | Space Grotesk (display) · Archivo (body) · JetBrains Mono (code) |
| Color | Lime `#BFF549` on near-black `#02040A` |
| Effects | CSS ambient orbs, grid overlay, smooth scroll |
| Fonts | Google Fonts |

---

## Running

Open `prompts.html` in any browser. No server needed.

---

## Design Notes

Built to demonstrate that AI tooling for a regulated brand doesn't have to look generic. The UI borrows from developer tool aesthetics (dark mode, monospace accents, grid bg) while staying on-brand for a premium wellness company.

---

## Part of the Triton AI Stack

This tool is one component of a broader AI system built for Triton Peptide Biologics Lab:

- **Protocol Reference Tool** — RAG-powered clinical decision support ([github.com/japgordon72/triton-peptide-protocol](https://github.com/japgordon72/triton-peptide-protocol))
- **Scroll-Stop Prompter** — Social content prompt library (this repo)

---

## Built With

- Vanilla HTML/CSS/JS
- Google Fonts
- Claude Code — AI-assisted development
