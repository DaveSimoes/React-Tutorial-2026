# React Tutorial 2026

### Learn React. Build real things. Become a better developer.

An open-source learning project designed to help developers understand React, strengthen their frontend skills, and build practical applications through clear explanations and hands-on examples.

**React Tutorial 2026** aims to evolve into a community-driven learning platform, covering the journey from React fundamentals to advanced frontend engineering.

[![GitHub stars](https://img.shields.io/github/stars/DaveSimoes/React-Tutorial-2026?style=for-the-badge)](https://github.com/DaveSimoes/React-Tutorial-2026/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/DaveSimoes/React-Tutorial-2026?style=for-the-badge)](https://github.com/DaveSimoes/React-Tutorial-2026/forks)
[![GitHub license](https://img.shields.io/github/license/DaveSimoes/React-Tutorial-2026?style=for-the-badge)](LICENSE)

---

## About the Project

Learning React is more than understanding components and hooks. It is about learning how to think, structure applications, manage state, handle data, test solutions, and solve real-world frontend problems.

This project brings together practical explanations and examples to make that learning journey more accessible.

Our long-term vision is to build **React Mastery Academy**: a free, open-source learning environment where developers can learn React, practice their skills, and prepare for real engineering challenges.

## Current Features

The project currently includes:

- Static documentation website.
- React learning content organized into chapters.
- Responsive documentation layout.
- Light and dark theme support.
- Navigation between learning topics.
- Static site build script using Node.js.

## Learning Topics

The current documentation covers 14 learning areas:

| # | Topic |
|---|---|
| 01 | Getting Started |
| 02 | JSX & Components |
| 03 | Props & State |
| 04 | React Hooks |
| 05 | Forms & Validation |
| 06 | Routing |
| 07 | Data Fetching |
| 08 | State Management |
| 09 | Performance Optimization |
| 10 | Testing |
| 11 | Advanced Patterns |
| 12 | React 2026 Features |
| 13 | Netlify Deployment |
| 14 | Community Learning Path |

## Getting Started

You can run the documentation locally in just a few steps.

### Prerequisites

- [Node.js](https://nodejs.org/) (for building the documentation).
- Python 3 (for the local preview server).

### 1. Clone the repository

```bash
git clone https://github.com/DaveSimoes/React-Tutorial-2026.git

cd React-Tutorial-2026
```

### 2. Build the documentation

```bash
npm run build
```

This generates the static website inside the `dist/` directory.

### 3. Preview locally

```bash
npm run preview
```

Open your browser at:

```text
http://localhost:4173
```

### Additional commands

Clean the generated build:

```bash
npm run clean
```

## Deployment

The documentation can be deployed to any static hosting provider.

For **Netlify**, use the following configuration:

| Setting | Value |
|---|---|
| Build command | `npm run build` |
| Publish directory | `dist` |

You can also deploy it using the Netlify CLI:

```bash
npm install -g netlify-cli

npm run build

netlify deploy --prod --dir=dist
```

## Project Roadmap

We are working toward a more complete learning experience.

Planned improvements include:

- Structured beginner, intermediate, and advanced learning paths.
- More practical coding exercises with commented solutions.
- Real-world React projects.
- TypeScript-focused learning materials.
- Frontend technical interview preparation.
- Interactive coding playground integration.
- English and Brazilian Portuguese content.
- Automated quality checks and testing.

These are planned improvements and are not all available in the current version.

See [ROADMAP.md](ROADMAP.md) for the development direction.

## Contributing

Contributions are welcome!

Whether you are fixing a typo, improving an explanation, adding an example, or proposing a new learning topic, your contribution can help make this project better.

Before submitting a pull request, please read our [Contributing Guidelines](CONTRIBUTING.md).

You can also explore existing discussions and open an issue to suggest improvements.

## Learning Resources

We believe learning should be supported by reliable and up-to-date resources.

The official React documentation is our primary reference:

- [React Official Documentation](https://react.dev/)
- [React Learn](https://react.dev/learn)
- [React API Reference](https://react.dev/reference/react)

## Community & Support

If you find this project useful:

- Give the repository a ⭐ on GitHub.
- Share it with other developers.
- Open an issue with suggestions or corrections.
- Contribute examples and improvements.

Every contribution helps the project grow.

## License

This project is distributed under the [MIT License](LICENSE).

You are free to use, modify, and distribute the project according to the license terms.

---

**Built for developers who want to go beyond learning React and start building with it.**

🌎 **Languages:** [English](README.md) | [Português (Brasil)](README.pt-BR.md)
