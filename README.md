# mono-docs-maintenance-platform

Architecture, design documents and project management for a modular web-based maintenance platform.

## Purpose

This repository manages architecture, design documents and project management artifacts for the Web Maintenance Platform project.

The project provides a documentation-first approach for building a modular maintenance platform using .NET and Blazor.

---

## ドキュメント構成

```text
mono-docs-maintenance-platform
│
├── .github
├── docs
│   ├── concept
│   ├── design
│   ├── project-management
│   ├── ui
│   ├── architecture
│   └── release
│
├── licenses
│   └── md2pdf-doc-template-LICENSE
│
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

---

## Contents

* Concept Design
* Basic Design
* External Design
* Internal Design
* Project Plan
* Phase Plans
* Risk Register
* Architecture
* Release Notes

Implementation samples are managed in separate repositories.

---

## Target Platform

This project is designed for a modular maintenance platform based on:

- .NET
- Blazor
- GitHub
- Docker (Optional)
- Terraform (Optional)

The platform is intended to support incremental development and future extensibility through a plugin-oriented architecture.

---

## PDF Generation

This repository manages design documents in Markdown format.

PDF generation is based on the following template:

https://github.com/tsuna-can-se/md2pdf-doc-template

For the required Node.js packages and build instructions,
please refer to the README of the template project.

The PDF generation environment itself is **not included** in this repository.

---

## Third-party Components

The PDF generation workflow is based on the following project.

- md2pdf-doc-template

The original license is included in:

```text
licenses/md2pdf-doc-template-LICENSE
```

---

## Custom Templates

This project adds the following templates.

- Project Logo
- Concept Design Template
- Basic Design Template
- Project Plan Template
- Phase Plan Template
- Risk Register Template

---

## Related Repositories

| Repository | Description |
|------------|-------------|
| mono-docs-maintenance-platform | Design documents |
| mono-sample-maintenance-platform | Sample implementation |
| mono-template-* | Reusable templates |

---

## PDF Output

Generated PDF files are output to:

```text
docs/output/
```

The required Node.js packages are not included and should be installed locally using npm.