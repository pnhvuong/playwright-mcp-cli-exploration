# Playwright MCP Overview

## 1. Introduction

Playwright MCP is a browser automation server that makes Playwright browser capabilities available to AI agents through the Model Context Protocol (MCP).

An AI agent can use the tools provided by the server to inspect web pages, interact with elements, and check the results of browser actions.

This allows an AI agent to automate browser tasks without requiring the user to write a traditional Playwright automation script for each task.

## 2. What Is Model Context Protocol (MCP)?

The Model Context Protocol (MCP) is an open protocol that standardizes how AI applications connect to external tools and data sources.

In a typical MCP setup:

- The **MCP host** is the AI application that provides the environment for the AI agent.
- The **MCP client** manages communication between the host and an MCP server.
- The **MCP server** provides tools or other capabilities to the AI application.
- The **AI agent** analyzes the user's request and decides when to use the available tools.

Playwright MCP uses MCP to make browser automation tools available to an AI agent.

## 3. Architecture

Playwright MCP uses the MCP client-server model to connect an AI application to browser automation capabilities.

### 3.1 Architecture Diagram

```text
+--------------------------------+
|           MCP Host             |
|                                |
|       GitHub Copilot           |
|                                |
|          AI Agent              |
|                                |
|          MCP Client            |
+---------------+----------------+
                |
                | MCP communication
                |
+---------------v----------------+
|       Playwright MCP Server    |
|                                |
|     Browser Automation Tools   |
|                                |
|          Playwright            |
+---------------+----------------+
                |
                | Browser control
                |
+---------------v----------------+
|            Browser             |
|                                |
|       Web Application          |
+--------------------------------+
```

The diagram shows the main responsibilities and communication flow. The MCP client is part of the host application. Playwright is used by the MCP server to control the browser; it is not a separate MCP server.

### 3.2 Main Components

| Component | Responsibility |
|---|---|
| MCP Host (GitHub Copilot) | Provides the AI application environment and hosts the MCP client. |
| AI Agent | Understands the user's request, plans the required actions, and analyzes the results. |
| MCP Client | Connects to the MCP server and sends tool requests. |
| Playwright MCP Server | Provides browser automation tools and handles their execution. |
| Playwright | Performs browser operations requested by the MCP server. |
| Browser | Runs the target web application and displays its pages. |

## 4. How Playwright MCP Works

A typical browser automation workflow follows these steps:

1. The user sends a browser automation request to the AI agent.
2. The AI agent analyzes the request and decides which browser actions are needed.
3. The AI agent requests the MCP client to invoke the required tool.
4. The MCP client sends the tool request to the Playwright MCP server.
5. The MCP server uses Playwright to perform the browser operation.
6. The tool result is returned to the AI agent through the MCP client.
7. The AI agent analyzes the result and decides whether another action is needed or whether the task is complete.

The agent can invoke multiple tools in sequence. It can use the result of one operation to decide what to do next.

## 5. Browser Automation Capabilities

Playwright MCP provides tools for browser interaction and inspection.

Common capabilities include:

| Capability | Description |
|---|---|
| Navigation | Open URLs and navigate between pages. |
| Page Inspection | Read page information through accessibility snapshots. |
| Element Identification | Find elements using information returned by page inspection. |
| User Interaction | Click elements, enter text, select options, and perform other supported actions. |
| State Verification | Inspect the page after an action to check the resulting state. |
| Screenshots | Capture the browser page as an image. |
| Browser Management | Manage pages, tabs, and browser interactions through available tools. |

The available tools depend on the Playwright MCP version and enabled capabilities. Some tool groups may require additional configuration.

For the current tool list, see the official [Playwright MCP Capabilities](https://playwright.dev/mcp/capabilities) documentation.

## 6. Page Inspection and Element Identification

An AI agent needs information about the current page before it can interact with the correct elements.

Playwright MCP provides page information through accessibility snapshots.

An accessibility snapshot represents the page as a structured tree of accessible elements. It can include information such as:

- Element roles, such as `button`, `textbox`, and `checkbox`.
- Accessible names and text.
- Element relationships and hierarchy.
- References that can be used by browser interaction tools.

The agent can use this information to identify elements and choose the appropriate action.

### Accessibility Snapshot vs. Screenshot

These two outputs serve different purposes:

| Output | Purpose |
|---|---|
| Accessibility Snapshot | Provides structured page information that can help the agent identify and interact with elements. |
| Screenshot | Provides a visual representation of the browser page. |

A screenshot is useful for visual inspection, but it should not be confused with an accessibility snapshot. The snapshot provides structured information for element interaction.

See the official documentation for [Snapshots](https://playwright.dev/mcp/snapshots) and [Screenshots](https://playwright.dev/mcp/tools/screenshots).

## 7. Browser Interaction and Verification

A typical interaction follows this pattern:

```text
Inspect Page
     |
     v
Identify Element
     |
     v
Perform Action
     |
     v
Inspect Updated Page
     |
     v
Verify Expected State
```

For example, when adding a todo item:

1. Inspect the TodoMVC page.
2. Identify the todo input field.
3. Enter the todo text.
4. Submit the input.
5. Inspect the updated page.
6. Verify that the new item is displayed.

The agent should check the resulting page state instead of assuming that an action succeeded.

## 8. Technical Considerations

When exploring Playwright MCP, pay attention to the following areas:

- **Tool Discovery:** How the MCP client makes the server's available tools accessible to the AI agent.
- **Tool Invocation:** How the agent selects and calls the required tools.
- **Context Usage:** How page information and tool results affect the agent's context.
- **Element Identification:** How the agent identifies the correct page elements.
- **Browser Session Management:** How browser state is maintained across multiple interactions.
- **Execution Feedback:** How successful actions, errors, and tool results are returned to the agent.
- **Capabilities and Configuration:** How server settings affect the tools available to the agent.

These areas will be investigated further through the experiments in this repository.

## 9. Installation and Configuration

The setup instructions for this repository are covered in the root `README.md`.

For detailed information about the MCP server configuration and GitHub Copilot integration, see the official documentation:

- [Playwright MCP – Getting Started](https://playwright.dev/docs/getting-started-mcp)
- [VS Code – Add and Use MCP Servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

## 10. References

- [Playwright MCP – Getting Started](https://playwright.dev/docs/getting-started-mcp)
- [Playwright MCP – Capabilities](https://playwright.dev/mcp/capabilities)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [VS Code MCP Configuration](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)