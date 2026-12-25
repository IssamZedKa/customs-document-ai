# Customs Document AI

![Cover](cover.jpg)

**Live demo:** https://issamzedka.github.io/customs-document-ai/
**Portfolio:** https://issamzedka.github.io/issam-services/

## Problem

Customs paperwork is manual, error-prone and slows down shipments.

## Solution

Demo that extracts key fields from customs documents and flags missing or inconsistent data before submission.

## Features

- Document field extraction demo
- Missing-data flags
- Consistency checks between fields
- Review queue for a human approver

## How it works

1. Document uploaded
2. Fields extracted and checked
3. Human approves or corrects

## Tech stack

HTML, CSS, JavaScript (static demo); production: OCR + validation rules

## Repository structure

```text
.
├── index.html          # Live demo (GitHub Pages entry point)
├── docs/
│   ├── architecture.md # System design and data flow
│   └── setup.md        # Local run + production setup
├── .gitignore
└── README.md
```

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Production version

This repository is the interactive demo. The production build connects the
same flow to real systems (store platform, WhatsApp Business API, CRM/Sheets,
n8n workflows) with the client's own credentials — see
[docs/setup.md](docs/setup.md). No real customer data or credentials are
stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies for Shopify and WordPress/WooCommerce.
