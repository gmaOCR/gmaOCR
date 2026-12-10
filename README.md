# Gregory Mariani

**Software developer: Odoo, Python and mobile, on self-hosted infrastructure, with AI-assisted engineering.**

I build business software end to end: Odoo modules and accounting localizations, Django and FastAPI services, a Flutter app in production on both stores, and the ARM64 Kubernetes platform that hosts most of it. Before software, I spent 20 years in electrical engineering and technical drawing, which still shapes how I work: tested, measured, documented.

[gregorymariani.com](https://gregorymariani.com/) · [LinkedIn](https://www.linkedin.com/in/gregorymariani/) · greg.at.gregorymariani.com

## What I work on

- **Odoo 17 to 20**: custom modules for SMEs (sales, stock, accounting, point of sale, website), accounting and payroll localizations for French Polynesia and New Caledonia, QWeb PDF reports, OWL front-end, Odoo.sh CI/CD and version upgrades.
- **Mobile**: FenuaDeal, a classifieds marketplace built with Flutter and Firebase, published on Google Play and the App Store.
- **Backend and web**: Django 5 with HTMX, Django REST Framework, FastAPI webhook bridges, React and Astro front-ends.
- **Systems programming**: Rust services (axum, WebAssembly), Go tooling, upstream C++ fixes.
- **Infrastructure**: GitOps on Raspberry Pi 5 Kubernetes (Flux CD, Sealed Secrets), self-hosted CI runners and container registry, continuous deployment with image scanning.
- **Security**: access-control reviews of Odoo addons (access rights, record rules, portal routes), host hardening, dependency and image patching.
- **AI engineering**: agentic development with Claude Code (a private plugin marketplace of rules, skills and hooks per stack), local LLM inference, OCR with vision-language models.

## Tech stack

| Area | Technologies |
| --- | --- |
| Languages | Python, TypeScript, JavaScript, Dart, Rust, Go, SQL, Bash, C++ (contributions) |
| ERP | Odoo 17 to 20 (ORM, OWL, QWeb, POS, Odoo.sh), OCA modules |
| Web | Django 5, Django REST Framework, HTMX, FastAPI, Flask, React, Astro, Alpine.js, Tailwind CSS |
| Mobile | Flutter, Firebase (Firestore, Cloud Functions, Security Rules), Algolia, Codemagic |
| Data and AI | PostgreSQL, MySQL, pgvector, Chroma, LanceDB, Elasticsearch, Pandas, NumPy, LangChain, Pydantic, FastMCP, Ollama, LocalAI, llama.cpp, PaddleOCR-VL |
| Infrastructure | Kubernetes, Flux CD, Sealed Secrets, Docker, GitHub Actions (self-hosted ARM64 runners), CircleCI, Cloudflare Tunnel, Nginx, Caddy, systemd, Sentry |
| Quality | pytest, Jest, Odoo test framework, Firebase emulators, mutation testing, Trivy |
| Security | Fail2Ban with AbuseIPDB, OpenVPN, reverse proxies, access-control auditing |
| Systems | Linux (Arch Linux ARM, Debian, Ubuntu), multi-arch builds (arm64, armv7, x86_64) |

## Featured projects

| Project | Description | Stack |
| --- | --- | --- |
| [breaker](https://github.com/gmaOCR/breaker) | Cost circuit-breaker for AI agents: set a hard budget on an agent run and stop it before it overspends. | Go |
| [unidecode-rs](https://github.com/gmaOCR/unidecode-rs) | Unicode to ASCII transliteration, faithful to the Python implementation. Python package on PyPI: [unidecode-pyo3](https://pypi.org/project/unidecode-pyo3/). | Rust, PyO3 |
| [slugify-rs](https://github.com/gmaOCR/slugify-rs) | Simple and fast slugs for text. Python package on PyPI: [slugify-rs](https://pypi.org/project/slugify-rs/). | Rust, PyO3 |
| [web_report_pdf_preview](https://github.com/TechDataGMA/web_report_pdf_preview) | Odoo 19 print preview for PDF reports: opens the report in a pdf.js dialog with Print and Download. | Odoo, JavaScript |
| [robot-kit-enfants](https://github.com/gmaOCR/robot-kit-enfants) | Robotics workshop kit for ages 7 to 17: Raspberry Pi Pico 2 W, MicroBlocks, then MicroPython (in French). | MicroPython |
| FenuaDeal ([Google Play](https://play.google.com/store/apps/details?id=com.fenuadeal.fenuadeal), [App Store](https://apps.apple.com/app/id6822443616)) | Classifieds marketplace app in production. | Flutter, Firebase |

Private work includes a real-time log-monitoring dashboard for fleets of Odoo instances (Rust, axum, SSE), a web PDF editor that changes one line and verifies the rest pixel by pixel (Rust compiled to WebAssembly), and Odoo business modules such as progress billing, customs duties and landed costs, and healthcare practice management.

## Open source contributions

- **[Django](https://github.com/django/django)**: email detection in `urlize` ([#18959](https://github.com/django/django/pull/18959)), `UnicodeEncodeError` on 8-bit attachments ([#19085](https://github.com/django/django/pull/19085)).
- **[django-oscar](https://github.com/django-oscar/django-oscar)** and **[django-oscar-api](https://github.com/django-oscar/django-oscar-api)**: admin baskets endpoint ([#363](https://github.com/django-oscar/django-oscar-api/pull/363)), crash on offers without discount ([#4424](https://github.com/django-oscar/django-oscar/pull/4424)).
- **[LocalAI](https://github.com/mudler/LocalAI)**: OpenAI-compatible video creation endpoint ([#6777](https://github.com/mudler/LocalAI/pull/6777)) and inpainting endpoint ([#7328](https://github.com/mudler/LocalAI/pull/7328)).
- **[OCA helpdesk](https://github.com/OCA/helpdesk)** (Odoo Community Association): access-control fix on the portal ticket closing route ([#1089](https://github.com/OCA/helpdesk/pull/1089)).
- **[yaze](https://github.com/scawful/yaze)** (C++ desktop editor): internationalization system and French localization ([#62](https://github.com/scawful/yaze/pull/62)), crash and robustness fixes ([#61](https://github.com/scawful/yaze/pull/61), [#60](https://github.com/scawful/yaze/pull/60)), Linux build fix ([#56](https://github.com/scawful/yaze/pull/56)).

## Currently

- Odoo 19 and 20: localizations, upgrades and multi-company modules.
- Running a self-hosted platform with GitOps, continuous deployment and performance measured after each release.
- Making agentic development reliable: per-stack rules, tests first, independent review before merge.

## GitHub activity

![GitHub metrics](./github-metrics.svg)
