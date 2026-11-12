# Playwright MCP & CLI Exploration

A hands-on exploration of Playwright MCP and Playwright CLI for AI-powered browser automation.

## 1. Overview

This repository explores two ways for AI agents to automate web browsers:

- **Playwright MCP:** Makes browser automation tools available to AI agents through the Model Context Protocol (MCP).
- **Playwright CLI:** Provides command-line tools and agent skills that allow coding agents to control a browser.

The goal is to understand how these tools work, how they integrate with AI agents such as GitHub Copilot, and how well they support common browser automation tasks.

## 2. Objectives

This exploration aims to:

- Understand how Playwright MCP and Playwright CLI work.
- Install and configure both tools.
- Connect both tools to GitHub Copilot.
- Run comparable browser automation scenarios.
- Evaluate their features, limitations, and ease of use.
- Record observations and compare the results.

### Out of Scope

This repository is not intended to:

- Build a production Playwright Test framework.
- Develop application-specific Page Objects or business flows.
- Migrate existing Selenium tests.

## 3. Prerequisites

Install the following tools before starting:

| Tool | Purpose |
| --- | --- |
| Node.js 18 or later | Runtime required by Playwright MCP |
| npm | Package manager, included with Node.js |
| Visual Studio Code | Development environment |
| GitHub Copilot | AI coding agent |
| Git | Version control |

Check your Node.js and npm versions:

```bash
node --version
npm --version
```

Check the current tool documentation for any additional requirements.

## 4. Getting Started

### 4.1 Clone the repository

```bash
git clone <repository-url>
cd playwright-mcp-cli-exploration
```

### 4.2 Set up Playwright MCP

The repository contains a workspace-level MCP configuration file:

```text
.mcp.json
```

Open the repository in Visual Studio Code and configure or enable the Playwright MCP server for GitHub Copilot.

Follow the instructions in Playwright MCP Overview.

### 4.3 Set up Playwright CLI

Install Playwright CLI and its agent skills, then verify that the CLI is available in your terminal.

Follow the instructions in Playwright CLI Overview.

> **Note:** Playwright CLI is different from the Playwright Test CLI. This repository explores browser control through Playwright CLI; it does not use `@playwright/test` as its test runner.

## 5. Repository Structure

```text
playwright-mcp-cli-exploration/
│
├── .mcp.json
├── .gitignore
├── package.json
│
├── docs/
│   ├── mcp-overview.md
│   ├── cli-overview.md
│   └── mcp-vs-cli.md
│
├── experiments/
│   ├── 01-basic-browser-interaction/
│   ├── 02-form-interaction/
│   ├── 03-element-verification/
│   └── ...
│
└── findings/
    └── comparison.md
```

### Directory Responsibilities

| Directory | Responsibility |
| --- | --- |
| `docs/` | Concepts, setup instructions, usage guides, and evaluation guidance. |
| `experiments/` | Individual scenarios, prompts, execution evidence, and observations. |
| `findings/` | Consolidated findings, evaluation results, and conclusions. |

Runtime directories such as `.playwright/` and `.playwright-mcp/` may be created while using the tools. These directories contain runtime data and are not part of the source documentation. Do not commit them unless there is a specific reason to share their contents.

## 6. Experiments

Each experiment uses a browser automation scenario to explore and evaluate the tools.

Initial scenarios:

| ID | Scenario | Purpose |
| --- | --- | --- |
| 01 | Basic Browser Interaction | Navigate to a page, inspect its content, and interact with elements. |
| 02 | Form Interaction | Fill in form fields and submit a form. |
| 03 | Element Verification | Identify elements and verify their states. |
| 04 | Dynamic Content | Interact with content that changes after user actions. |
| 05 | Error Handling | Observe how the agent handles failed actions and unexpected results. |
| 06 | Multi-step Workflow | Complete a sequence of related browser actions. |

Each experiment should contain the following files when they are relevant:

- `README.md` – Objective, scope, scenario, and expected results.
- `prompt.md` – The exact prompt sent to the AI agent.
- `notes.md` – Actual execution observations, issues, and deviations.
- `screenshots/` – Screenshots and other visual evidence.

Example:

```text
experiments/
└── 01-basic-browser-interaction/
    ├── README.md
    ├── README.vi.md
    ├── prompt.md
    ├── notes.md
    └── screenshots/
        ├── initial-state.png
        └── final-state.png
```

## 7. Evaluation Criteria

Evaluate both approaches using comparable scenarios and conditions.

| Evaluation Area | What to Investigate |
| --- | --- |
| Setup Complexity | How easy is each tool to install and configure? |
| Agent Integration | How easily can an AI agent discover and use the tools? |
| Browser Interaction | How effectively can the agent interact with a web application? |
| Element Identification | How does the agent find and target page elements? |
| Context Usage | How much context does the agent use during a workflow? |
| Execution Time | How long does the agent take to complete a workflow? |
| Debugging | How easy is it to understand and investigate failures? |
| Reliability | Can the agent complete the same scenario consistently? |

Record the detailed evaluation and conclusions in:

```text
findings/comparison.md
```

See MCP vs CLI for the evaluation approach.

## 8. Documentation

| Document | Description |
| --- | --- |
| Playwright MCP Overview | MCP concepts, architecture, configuration, and usage. |
| Playwright CLI Overview | CLI installation, configuration, commands, and agent skills. |
| MCP vs CLI | Evaluation approach and comparison criteria. |

## 9. Working Principles

To keep the exploration consistent and useful:

1. Use comparable scenarios for both tools whenever possible.
2. Use the same target application and test data when comparing results.
3. Save the exact prompts used during execution.
4. Record actual observations and supporting evidence.
5. Verify the browser state before reporting an action as successful.
6. Separate observed results from assumptions.
7. Do not draw conclusions before collecting enough evidence.

## 10. Official References

- [Playwright MCP](https://playwright.dev/docs/getting-started-mcp)
- [Playwright CLI](https://playwright.dev/docs/getting-started-cli)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [VS Code MCP Servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers)