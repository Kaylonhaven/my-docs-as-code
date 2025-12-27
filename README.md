# Docs-as-Code Starter Project

This is a simple, interactive web application designed to demonstrate the fundamentals of the "Docs-as-Code" workflow. The project features a basic HTML/CSS interface with a JavaScript-powered status tracker and a mock API service.

## Project Description
This project serves as a practical tool for developers to learn how to manage documentation alongside source code. It includes:
- A responsive user interface.
- A functional "Status" button that logs time-stamped interactions.
- A built-in `fakeApi` object accessible via the browser console for testing.

## Installation and Setup
To set up this project locally, follow these steps:

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Kaylonhaven/my-docs-as-code.git
   ```
2. **Navigate to the Directory**:
   ```bash
   cd my-docs-as-code
   ```
3. **Run the Application**:
   - Open `index.html` directly in any web browser.
   - For a better experience, use a local server like VS Code's **Live Server** extension.

## Usage Example
### Basic UI Interaction
1. Open the app in your browser.
2. Click the **"Click me"** button.
3. The page will instantly update the "Status" text to show the exact time of the click.

### Developer API Usage
You can test the project's mock API by opening your browser's Developer Tools (F12) and typing:
```javascript
window.fakeApi.ping("test message");
```
**Expected Output:** An object containing `ok: true`, your message, and a timestamp.

## Contribution Guidelines
We follow a strict "Docs-as-Code" workflow to maintain quality. Please follow these rules:

1. **Issues First**: Every new feature, bug fix, or documentation update must start as a **GitHub Issue**.
2. **Branching**: Do not commit directly to the `main` branch. Create a descriptive branch for your work (e.g., `docs/readme-update` or `feature/add-animation`).
3. **Pull Requests (PRs)**:
   - When your changes are ready, open a PR from your branch to `main`.
   - **Linking Issues**: Your PR description **must** explicitly state which issue it addresses using the keyword `Closes #issue-number` (e.g., `Closes #1`).
4. **Review**: Wait for the PR to be reviewed and merged by a team lead.

---
*Developed for ITEC 325 – Project Skills for Developers.*
