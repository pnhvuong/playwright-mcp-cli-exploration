# Experiment 01 – Basic Browser Interaction

## 1. Objective

Verify that GitHub Copilot can use Playwright MCP to control a browser and complete a basic TodoMVC workflow.

The experiment focuses on navigation, page inspection, element interaction, and state verification.

## 2. Scope

This experiment covers:

- Browser navigation.
- Accessibility snapshot inspection.
- Element identification.
- Text input and submission.
- Todo item interaction.
- Final state verification.
- Screenshot capture.

## 3. Test Scenario

| Step | Action | Expected Result |
|---|---|---|
| 1 | Navigate to the TodoMVC application. | The application loads successfully. |
| 2 | Inspect the page using an accessibility snapshot. | The page structure and available elements can be inspected. |
| 3 | Add two todo items. | Both todo items appear in the list. |
| 4 | Mark the first todo item as completed. | The first item is marked as completed. |
| 5 | Inspect the updated page. | The updated todo list and item states are available for inspection. |
| 6 | Verify the final state. | Both items exist. The first item is completed, and the second item remains active. |
| 7 | Capture the final screenshot. | The final browser state is saved as an image. |

## 4. Test Data

| Field | Value |
|---|---|
| Todo item 1 | Buy groceries |
| Todo item 2 | Learn Playwright MCP |

## 5. Execution Information

Complete this section after running the experiment.

| Property | Value |
|---|---|
| Tool | Playwright MCP |
| AI Agent | GitHub Copilot |
| Target Application | [TodoMVC Demo](https://demo.playwright.dev/todomvc/) |
| Browser | To be recorded |
| Execution Date | To be recorded |
| Status | Not Run |

## 6. Evidence

Save the screenshots in the `screenshots/` directory.

| Evidence | File |
|---|---|
| Initial browser state | `screenshots/initial-state.png` |
| Final browser state | `screenshots/final-state.png` |

An accessibility snapshot is structured page information, not a screenshot. Capture screenshots separately when visual evidence is required.

## 7. Observations

Record actual observations after execution:

- **Browser Launch:** Did the browser start successfully?
- **MCP Tool Discovery:** Were the required browser tools available to GitHub Copilot?
- **Page Inspection:** Could the agent inspect the page structure?
- **Element Identification:** Could the agent identify the correct elements?
- **Browser Interaction:** Could the agent complete the required actions?
- **State Verification:** Did the agent verify the final todo states?
- **Screenshot Capture:** Were the screenshots saved to the expected files?

## 8. Issues and Deviations

Record any errors, unexpected behavior, or manual intervention required during execution.

Also record any differences between the planned scenario and the actual execution.

If no issues occur, record that the experiment completed without known issues.

## 9. Conclusion

Summarize the experiment outcome based on the execution evidence.

Include:

- Whether the expected result was achieved.
- Which actions worked as expected.
- Any limitations or issues observed.
- Any points that should be investigated in later experiments.

Do not draw conclusions before the experiment has been executed.