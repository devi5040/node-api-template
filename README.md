<div align="center">

# 🚀 Node API Template

### Production-ready Node.js & TypeScript API template with modern tooling, CI/CD, and best practices.

Build scalable, maintainable, and production-grade REST APIs faster with a clean project structure, automated workflows, and a great developer experience.

![TypeScript](https://img.shields.io/badge/TypeScript-Ready-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5.x-000000?logo=express)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Build](https://img.shields.io/github/actions/workflow/status/devi5040/node-api-template/ci.yml?branch=master&label=CI)
![GitHub Issues](https://img.shields.io/github/issues/devi5040/node-api-template)
![GitHub Stars](https://img.shields.io/github/stars/devi5040/node-api-template)

</div>

---

# 📖 Table of Contents

- [Why Node API Template?](#-why-node-api-template)
- [Features](#-features)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Project](#running-the-project)
- [Available Scripts](#-available-scripts)
- [Technology Stack](#-technology-stack)
- [Code Quality](#-code-quality)
- [Continuous Integration](#-continuous-integration)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

# 🚀 Why Node API Template?

Starting every backend project from scratch is repetitive.

This template provides a solid production-ready foundation so you can focus on building features instead of configuring tooling.

It includes:

- Modern TypeScript setup
- Express.js
- ESLint & Prettier
- GitHub Actions
- Testing support
- Structured project architecture
- Production-ready configuration

---

# ✨ Features

- ⚡ Node.js + TypeScript
- 🚀 Express 5
- 📁 Clean and scalable project structure
- 🎯 ESLint configuration
- 💅 Prettier formatting
- 🔄 GitHub Actions CI
- 🧪 Vitest testing support
- 📝 Environment variable support
- 🛡 Helmet security middleware
- 🌍 CORS enabled
- 📦 Compression middleware
- 📋 Zod validation
- 📑 GitHub Issue & PR Templates
- 🔥 Developer-friendly scripts

---

# 📁 Project Structure

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── src/
│
├── tests/
│
├── server.ts
├── package.json
├── tsconfig.json
├── eslint.config.js
├── .prettierrc
├── .prettierignore
├── .gitignore
└── README.md
```

---

# 🚀 Getting Started

## Prerequisites

- Node.js 20+
- npm

---

## Installation

Clone the repository

```bash
git clone https://github.com/devi5040/node-api-template.git
```

Navigate into the project

```bash
cd node-api-template
```

Install dependencies

```bash
npm install
```

---

## Running the Project

Development

```bash
npm run dev
```

Build

```bash
npm run build
```

Production

```bash
npm start
```

Run tests

```bash
npm test
```

---

# 📜 Available Scripts

| Script                 | Description                |
| ---------------------- | -------------------------- |
| `npm run dev`          | Start development server   |
| `npm run build`        | Build TypeScript project   |
| `npm start`            | Run production build       |
| `npm test`             | Run tests                  |
| `npm run lint`         | Run ESLint                 |
| `npm run lint:fix`     | Fix ESLint issues          |
| `npm run format`       | Format code using Prettier |
| `npm run format:check` | Verify formatting          |

---

# 🛠 Technology Stack

## Runtime

- Node.js
- Express
- TypeScript

## Security

- Helmet
- CORS

## Validation

- Zod

## Logging

- Pino

## Tooling

- ESLint
- Prettier
- GitHub Actions

## Testing

- Vitest
- Supertest

---

# 🎯 Code Quality

This template enforces high-quality code through:

- ESLint
- Prettier
- TypeScript
- Pull Request Templates
- Issue Templates

Every pull request is automatically validated through GitHub Actions.

---

# 🔄 Continuous Integration

Every push and pull request automatically runs:

- Install dependencies
- ESLint
- Prettier formatting check
- Build validation
- Tests _(coming soon)_

---

# 🗺 Roadmap

- [x] TypeScript setup
- [x] Express integration
- [x] ESLint
- [x] Prettier
- [x] GitHub Actions
- [x] Issue Templates
- [x] PR Template
- [ ] Swagger/OpenAPI
- [ ] Docker support
- [ ] Authentication module
- [ ] Rate Limiter
- [ ] Logger middleware
- [ ] Global Error Handler
- [ ] Request Validation
- [ ] Health Check Endpoint
- [ ] Release Workflow

---

# 🤝 Contributing

Contributions are always welcome!

Please:

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a Pull Request.

Please make sure:

- Code passes ESLint.
- Code is formatted with Prettier.
- The project builds successfully.
- Relevant tests are added when applicable.

---

# 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for more details.

---

<div align="center">

### ⭐ If you find this project useful, consider giving it a star!

Made with ❤️ by **Deviprasad Rai**

</div>
