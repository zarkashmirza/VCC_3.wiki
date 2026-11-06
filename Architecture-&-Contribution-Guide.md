# Architecture & Contribution Guide

*(Navigation: [Home](Home) | [Getting Started](Getting-Started) | [User Guide & Features](User-Guide-and-Features) | [Architecture & Contributing](Architecture-and-Contributing))* | *[Credits & Acknowledgements](Credits-&-Acknowledgements)*

This document outlines the software architecture of **Alien Archives Industry** and provides guidelines for developers wishing to contribute.

---

## Software Architecture

The platform uses a standard client-server architecture designed for modular expansion:

```text
VCC_3/
├── assets/          # Static media, logos, and UI graphics
├── config/          # Application and database configurations
├── public/          # Static HTML assets and bundled frontend code
├── src/             # Core source directory
│   ├── database/    # ORM schemas, migration scripts, and seed data
│   ├── missions/    # Interactive narrative logic and state machine
│   └── ui/          # UI components, layout templates, and styling
├── .gitignore       # Git exclusion rules
├── LICENSE          # MIT License agreement
└── README.md        # Project landing page
```

---

## Contributing Guidelines

We welcome community contributions! Please follow these steps to submit changes:

1. **Fork the Repository:** Create your own copy of the repository on GitHub.
2. **Create a Feature Branch:** 
   ```bash
   git checkout -b feature/NewFeatureName
   ```
3. **Commit Changes:** Use descriptive commit messages following project conventions:
   ```bash
   git commit -m "Add filter control to Alien Database UI"
   ```
4. **Push Branch:** Push your branch to GitHub:
   ```bash
   git push origin feature/NewFeatureName
   ```
5. **Open a Pull Request:** Submit a PR targeting the `main` branch with a summary of changes made.