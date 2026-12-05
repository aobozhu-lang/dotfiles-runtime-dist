# dotfiles-runtime-dist

Pre-compiled runtime distributions, localized dotfile manifests, and static environment assets for headless workstation bootstrapping.

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()
[![Artifact Release](https://img.shields.io/badge/dist-v2.18.4-blue.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Overview

This repository hosts compiled runtime configs, portable toolchain stubs, and pre-packaged environment payloads optimized for non-interactive shell initialization. It serves as a static distribution endpoint (`runtime-dist`) for provisioning automated remote environments and ephemeral dev containers.

## Repository Layout

```text
.
├── CNAME                         # Custom domain binding (humanistic-care.org)
├── README.md                     # Repository documentation & layout manifest
├── robots.txt                    # Search engine crawler directives & sitemap pointer
├── sitemap.xml                   # XML sitemap covering index and 9 subpages
├── index.html                    # Home page (Humanistic Care Research Initiative)
├── style.css                     # Shared baseline stylesheet
├── subclinical.html              # Sub-clinical Care section page
├── ai-ethics.html                # AI & Ethics section page
├── toolkits.html                 # Open Toolkits & SADB-2026 datasets page
├── governance.html               # Governance & Ethical Charter page
├── team.html                     # Investigators & API compute protocol page
├── paper-subclinical-llm.html    # Working Paper 01: Sub-clinical distress & LLMs
├── paper-crisis-guardrails.html  # Working Paper 02: Crisis hallucinations & guardrails
├── paper-caregiver-ai.html       # Working Paper 03: Caregiver cognitive offloading & AI
└── paper-parasocial-attachment.html # Working Paper 04: Parasocial attachment & PBS
```
