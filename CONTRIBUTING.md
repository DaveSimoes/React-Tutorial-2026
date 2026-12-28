# Contributing to React Tutorial 2026

First of all, thank you for considering contributing to React Tutorial 2026!

Our goal is to build a free, community-driven React learning platform that helps developers improve their skills through practical examples, clear explanations, and real-world projects.

Every contribution matters, whether it is a documentation correction, a new example, an improvement to an existing lesson, or a new learning resource.

We welcome developers of all experience levels.

---

## Table of Contents

- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Ways to Contribute](#ways-to-contribute)
- [Contribution Workflow](#contribution-workflow)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Guidelines](#pull-request-guidelines)
- [Code and Documentation Standards](#code-and-documentation-standards)
- [Reporting Issues](#reporting-issues)
- [Community Expectations](#community-expectations)

---

## Getting Started

Before contributing, make sure you have:

- [Git](https://git-scm.com/) installed.
- [Node.js](https://nodejs.org/) installed.
- A GitHub account.

For local preview, Python 3 is also required.

You do not need to be a React expert to contribute!

---

## Development Setup

### 1. Fork the repository

Create your own fork through GitHub:

https://github.com/DaveSimoes/React-Tutorial-2026

### 2. Clone your fork

```bash
git clone https://github.com/YOUR_USERNAME/React-Tutorial-2026.git

cd React-Tutorial-2026
```

Replace `YOUR_USERNAME` with your GitHub username.

### 3. Add the original repository as upstream

```bash
git remote add upstream https://github.com/DaveSimoes/React-Tutorial-2026.git
```

### 4. Create a branch

Use a descriptive branch name:

```bash
git checkout -b docs/improve-hooks-lesson
```

Suggested prefixes:

| Prefix | Purpose |
|---|---|
| `docs/` | Documentation improvements |
| `feat/` | New features or examples |
| `fix/` | Bug fixes |
| `refactor/` | Code improvements |
| `test/` | Tests and quality improvements |

### 5. Build the documentation

```bash
npm run build
```

### 6. Preview locally

```bash
npm run preview
```

Open:

http://localhost:4173

Make sure your changes work as expected before submitting them.

---

## Ways to Contribute

There are many ways to help the project grow.

### Documentation

- Correct spelling and grammar.
- Improve explanations.
- Add practical examples.
- Clarify complex React concepts.
- Update outdated information.

### React Examples

- Add beginner-friendly examples.
- Improve existing implementations.
- Demonstrate recommended React patterns.
- Explain common mistakes and how to avoid them.

### Learning Resources

- Suggest new lessons.
- Propose exercises and challenges.
- Add interview preparation questions.
- Recommend reliable learning resources.

### Project Improvements

- Report bugs.
- Improve accessibility.
- Suggest UI and usability improvements.
- Help improve performance and maintainability.

---

## Contribution Workflow

We follow a simple contribution process.

1. Find an existing issue or create a new one describing your proposal.
2. Fork the repository.
3. Create a dedicated branch.
4. Implement your changes.
5. Build and preview the documentation.
6. Review your changes.
7. Commit and push your branch.
8. Open a Pull Request.

Keep contributions focused. Smaller pull requests are generally easier to review and merge.

---

## Commit Guidelines

Use clear and descriptive commit messages.

We recommend the Conventional Commits style:

```text
type(scope): short description
```

Examples:

```bash
git commit -m "docs(hooks): improve useEffect explanation"

git commit -m "feat(examples): add custom hook example"

git commit -m "fix(docs): correct routing example"
```

Common types:

- `feat`: new functionality.
- `fix`: bug fix.
- `docs`: documentation changes.
- `refactor`: code restructuring.
- `test`: test-related changes.
- `chore`: maintenance tasks.

---

## Pull Request Guidelines

Before submitting a Pull Request, please make sure:

- [ ] Your branch contains only relevant changes.
- [ ] The documentation build completes successfully.
- [ ] You have previewed your changes locally.
- [ ] Code examples are readable and correctly formatted.
- [ ] Technical explanations are accurate.
- [ ] External references point to reliable sources.
- [ ] Your Pull Request includes a clear description.

### Pull Request Description

Please include:

**What changed?**

Briefly describe your contribution.

**Why is this change necessary?**

Explain the problem or learning improvement it addresses.

**How was it tested?**

Describe the checks you performed.

**Related issue:**

Reference the relevant GitHub issue, if applicable.

---

## Code and Documentation Standards

We aim to maintain a consistent and beginner-friendly learning experience.

### Code Examples

- Prefer readable and maintainable code.
- Use meaningful variable and function names.
- Follow current React recommendations.
- Avoid unnecessary complexity.
- Explain important implementation decisions.
- Include complete examples whenever possible.

### Documentation

- Use clear and accessible language.
- Break complex subjects into smaller sections.
- Include practical examples whenever possible.
- Link to official documentation when appropriate.
- Avoid presenting outdated practices as recommended solutions.

### Technical Accuracy

The official React documentation should be the primary reference for React-related topics:

https://react.dev/

When introducing new APIs or features, verify their availability and compatibility before documenting them.

---

## Reporting Issues

Found a bug or an error in the documentation?

Please open a GitHub issue with:

- A clear title.
- A description of the problem.
- Steps to reproduce it, when applicable.
- Expected and actual behavior.
- Screenshots or code examples, when useful.

Before opening a new issue, check whether a similar report already exists.

---

## Community Expectations

We want this project to be a welcoming environment for everyone.

Please:

- Be respectful and constructive.
- Welcome beginners and experienced developers alike.
- Provide helpful feedback.
- Focus discussions on improving the project.
- Be open to different approaches and perspectives.

---

## Thank You!

Your time and effort help make React Tutorial 2026 better for everyone.

Whether you contribute one line of documentation or an entire learning module, we appreciate your participation.

**Let's learn, build, and grow together!**

