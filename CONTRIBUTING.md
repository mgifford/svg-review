# Contributing to `svg-review`

Welcome! Thank you for your interest in contributing to **`mgifford/svg-review`**—a project focused on reviewing, auditing, and inspecting Scalable Vector Graphics (SVG) assets and web/report outputs for accessibility, structural/semantic quality, security, and file size/performance. Whether you are refining SVG review rules or checklists, improving report formatting or documentation, updating automation workflows, or sharing practical insights, your help is genuinely appreciated.

We especially welcome **people with disabilities** as valuable contributors. SVG accessibility—such as meaningful `<title>` and `<desc>` elements, proper `role` and `aria-*` semantics, light/dark mode contrast, keyboard focusability, and screen-reader behavior—is strongest when shaped by people with lived experience of assistive technologies, screen readers, low vision, keyboard navigation, and diverse workflows. If anything in our repository, issue tracker, documentation, or contribution process creates a barrier for you, please let us know—we want to make contributing welcoming, clear, and accessible.

Inspired by [The Good Docs Project `CONTRIBUTING.md` template](https://gitlab.com/tgdp/templates/-/blob/main/CONTRIBUTING.md), this guide helps you get set up, contribute effectively, and collaborate with the community.

---

## Table of Contents

- [Ways to Contribute](#ways-to-contribute)
- [Setting Up the Development Environment](#setting-up-the-development-environment)
- [Coding Standards and Style Guidelines](#coding-standards-and-style-guidelines)
- [Testing Requirements](#testing-requirements)
- [Reporting Bugs and Requesting Features](#reporting-bugs-and-requesting-features)
- [Submitting Changes (Pull Request Process)](#submitting-changes-pull-request-process)
- [Code Review Process](#code-review-process)
- [Community Guidelines and Communication Channels](#community-guidelines-and-communication-channels)

---

## Ways to Contribute

You do not need to write code to make a meaningful impact on `svg-review`:

- **SVG Accessibility & Design Expertise:** Help identify real-world SVG barriers (such as missing accessible names, decorative vs. meaningful SVG handling, light/dark mode contrast, or complex diagram/chart descriptions) and clarify where automated checks require human inspection.
- **Documentation & Plain-Language Guides:** Improve setup instructions, review criteria, SVG pattern examples, and report explanations so newcomers and practitioners can follow along easily.
- **Bug Reports & Sample Fixtures:** Report false positives or missed SVG issues, share minimal/sanitized SVG test cases, and clarify reproduction steps.
- **Code, Scripts & Automation:** Contribute to scanning/auditing scripts, HTML/CSS/JS report or review UI assets, and GitHub Actions workflows.
- **Testing & Verification:** Run reviews on sample SVGs and web pages, verify rendered report output and accessibility, and help catch regressions.

---

## Setting Up the Development Environment

`svg-review` uses web and automation tooling (such as Node.js/npm scripts, SVG/HTML/CSS/JavaScript inspection or reporting assets, and GitHub Actions workflows). Check the repository root and `package.json` for exact commands and directory layout.

### Prerequisites

- **Git** (recent version)
- **Node.js** and **npm** (an active LTS release, such as via `nvm` or `fnm`, if the project uses Node/npm scripts)
- A **GitHub account** (to fork, open issues, and submit pull requests)

### Fork and Clone

1. Fork `mgifford/svg-review` on GitHub.
2. Clone your fork locally and add `upstream`:

```bash
git clone [https://github.com/](https://github.com/)<your-username>/svg-review.git
cd svg-review
git remote add upstream [https://github.com/mgifford/svg-review.git](https://github.com/mgifford/svg-review.git)
```

### Install Dependencies and Run Locally

1. Install dependencies (if a `package.json` and lockfile are present):

```bash
node -v
npm -v
npm ci
```

2. Inspect `package.json` and repository scripts/workflows to see available commands for linting, testing, building, and running SVG reviews:

```bash
cat package.json
```

3. Run local checks or scripts defined in `package.json` (for example):

```bash
npm test
```

When reviewing or testing SVG files locally, only inspect authorized or safe test assets, avoid committing secrets or sensitive data, and keep generated reports or artifacts organized according to repository conventions.

---

## Coding Standards and Style Guidelines

Keep changes clean, readable, accessible, and consistent with the rest of the repository:

- **Follow existing project conventions:** Match the existing code style, naming patterns, file structure, and script conventions. Run configured linters or formatters before opening a pull request.
- **Model accessible, safe SVG practices in examples and reports:** Ensure sample SVGs and generated web reports use clear semantics, proper accessible names/descriptions (`<title>`, `<desc>`, `aria-labelledby`, or intentional decorative handling where appropriate), light/dark mode contrast awareness, and safe markup free of embedded scripts or untrusted payloads.
- **Keep automated review limits clear:** Clearly distinguish automated checks from manual visual and assistive-technology review so users do not treat an automated pass as proof of full accessibility or security.
- **Avoid secrets and sensitive data:** Never commit API keys, tokens, credentials, or private/proprietary SVG files or screenshots.
- **Keep PRs focused:** Address one bug, check, or enhancement per pull request rather than mixing unrelated changes.

---

## Testing Requirements

Testing helps keep SVG checks accurate, reports reliable, and workflows stable:

- **Run existing checks and tests:** Execute configured test, lint, or validation commands in `package.json` (and check workflow YAML syntax if editing GitHub Actions) before submitting a PR.
- **Add tests or fixtures for new behavior or fixes:** When adding or updating SVG review checks, parsers, or report formatting, include test cases or sample SVGs covering expected results and edge cases.
- **Verify rendered output and accessibility:** If your change affects HTML/CSS/JS review pages or generated reports, verify that output renders cleanly across themes/viewports, stays keyboard and screen-reader accessible, and does not introduce regressions.
- **Document what you tested:** List the commands you ran and any fixture or visual/assistive-technology checks you performed in your pull request description.

---

## Reporting Bugs and Requesting Features

Before opening a new issue, search existing issues and pull requests to check whether the topic is already open.

### Reporting a Bug

Open a bug issue with:

- **A clear, descriptive title** summarizing the problem.
- **Steps to reproduce** from a clean state (including commands, configuration, or a minimal sample SVG/input).
- **Expected behavior** vs. **actual behavior** (including error messages, logs, or stack traces).
- **Environment details** (OS, runtime/Node version, browser or assistive technology if relevant to viewing reports/SVGs, and branch/commit).
- **Accessibility impact** if the bug affects keyboard navigation, screen readers, contrast, or readability.

### Requesting a Feature

Open a feature request with:

- **The problem or use case** you want to solve and why it matters for SVG review or reporting.
- **Proposed behavior or solution**, including how it fits `svg-review`.
- **Alternatives considered** and any trade-offs, performance/size impacts, or compatibility notes.

---

## Submitting Changes (Pull Request Process)

1. **Create a branch** from the latest default branch (`main`):

```bash
git checkout main
git pull upstream main
git checkout -b feat/short-descriptive-name
```

2. **Make small, focused commits** with clear messages (for example, `fix: handle missing title element in meaningful svg check`).
3. **Sync with `upstream/main`** and resolve any merge conflicts cleanly.
4. **Push to your fork**:

```bash
git push -u origin feat/short-descriptive-name
```

5. **Open a Pull Request** against `mgifford/svg-review` (`main`):
   - Describe **what** changed and **why**.
   - Link any related issues (for example, `Closes #123` or `Related to #123`).
   - Summarize how you tested your changes.
   - Use **Draft** status while a PR is still in progress or needs early feedback.

---

## Code Review Process

Code review is a collaborative process focused on quality, clarity, and shared learning:

- **What reviewers look for:** Correctness, edge cases, adherence to repository conventions, test/fixture coverage, documentation clarity, accuracy of SVG review logic, and accessibility/safety of any SVG or report output.
- **Iterating on feedback:** Reviewers may ask questions, suggest improvements, or request changes. Respond thoughtfully, push updates to your branch, and let reviewers know when updates are ready.
- **Merging:** Once review comments are addressed and required checks pass, a maintainer will merge the PR.

---

## Community Guidelines and Communication Channels

### Inclusive & Welcoming Conduct

We want everyone—especially newcomers and people with disabilities—to feel respected, safe, and supported when contributing to `svg-review`:

- Be kind, patient, and constructive in issues, pull requests, and discussions.
- Critique ideas and code, never people.
- Respect varied schedules, communication styles, and assistive technologies.
- Follow any `CODE_OF_CONDUCT.md` guidelines in the repository.

### Communication Channels

- **GitHub Issues:** Best for bug reports, feature requests, accessibility barriers, and focused questions about specific SVG checks or workflows.
- **GitHub Pull Requests:** Best for discussing specific code, documentation, report, or workflow changes.
- **GitHub Discussions (if enabled):** Best for broader ideas, open-ended questions, and community brainstorming.

If you are contributing for the first time or need an accommodation to participate, mention it in your issue or pull request—we are glad to help you get started.
