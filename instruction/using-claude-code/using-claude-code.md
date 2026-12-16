# Using Claude Code

While tools like GitHub Copilot provide AI assistance directly within your text editor, **Claude Code** represents a shift toward agentic AI workflows. Claude Code is a command-line interface (CLI) tool developed by Anthropic that allows an AI agent to interact directly with your local development environment. Unlike a standard chatbot, it can see your file structure, read code, execute terminal commands, and perform complex refactoring tasks across multiple files autonomously.

For a university student, Claude Code is particularly powerful because it bridges the gap between high-level architectural ideas and the granular execution of terminal commands and file management. It acts less like an editor tool and more like a peer developer sitting at your keyboard.

## How Claude Code Works

Claude Code operates as a stateful agent. When you run the `claude` command in your terminal, the tool initializes a session where it gathers context about your current directory. It uses a specialized model and harness optimized for coding tasks.

The core of its functionality lies in "tool use." When you give Claude a prompt, it doesn't just output text; it decides which tools it needs to use to accomplish the goal. These tools include:

1.  **File System Tools:** Searching for files, reading content, and writing edits.
2.  **Terminal Tools:** Running compilers, linters, or test suites to verify that the code it wrote actually works.
3.  **Search Tools:** Using `grep` or similar patterns to find usages of functions across a large codebase.

```mermaid
%%{init: { 'theme': 'neutral', 'themeVariables': { 'mainBkg': '#ffffff', 'lineColor': '#000000', 'primaryTextColor': '#000000', 'actorBorder': '#000000', 'participantBorder': '#000000', 'noteBorderColor': '#000000' } }}%%
sequenceDiagram
    participant User
    participant CLI as Claude Code CLI
    participant LLM as Claude 3.5 Sonnet
    participant OS as File System / Terminal

    User->>CLI: "Add a login form to my app"
    CLI->>LLM: Send prompt + file context
    LLM->>CLI: Request to read index.html
    CLI->>OS: Read file content
    OS->>CLI: Return content
    CLI->>LLM: Provide file content
    LLM->>CLI: Request to write new code & run 'npm test'
    CLI->>OS: Write files & execute command
    OS->>CLI: Result: Tests passed
    CLI->>User: "Feature added and verified."
```

## Getting Started

To use Claude Code, you must have Node.js installed on your machine. You can install the tool globally using `npm`:

`npm install -g @anthropic-ai/claude-code`

Once installed, you can navigate to any project folder and run `claude`. The first time you run it, you will be prompted to authenticate with your Anthropic account.

## Creating a Web Application with Vite

Vite is the standard build tool for modern web development. While you could run the Vite initialization commands manually, Claude Code can handle the entire setup process, including configuration and boilerplate removal.

Suppose you want to start a new project. You can run:

`claude "Create a new Vite project named 'my-portfolio' using React and TypeScript. Remove the default styling and create a simple homepage."`

Claude will perform the following steps:
- Execute `npm create vite@latest`.
- Choose the appropriate framework options.
- Install dependencies using `npm install`.
- Edit `App.tsx` and `App.css` to clean up the default Vite template.
- Start a development server to ensure everything is working.

By the time the agent finishes, you have a clean slate ready for development, without having to remember the specific flags for the Vite CLI.

## Adding Features to an Existing Application

The true strength of Claude Code is its ability to understand existing context. In previous topics, you may have started a "Startup" application. If you have an existing codebase, Claude can analyze your patterns and implement new features that match your style.

### Example: Adding a Theme Toggle

If you have a website and want to add a Dark Mode toggle, you can simply ask:

`claude "Implement a dark mode toggle using Tailwind CSS. Add a button to the Navbar and ensure the preference is saved in local storage."`

Claude will:
1.  Search for your `Navbar` component.
2.  Check your `tailwind.config.js` to see if `darkMode` is enabled.
3.  Modify the config if necessary.
4.  Write the logic for the toggle button.
5.  Test the build to ensure no syntax errors were introduced.


### The Claude Chrome Extension

![claudeChromeExtension.png](claudeChromeExtension.png)

While Claude Code is incredibly efficient at writing and running backend scripts or unit tests, web development often requires "eyes" on the browser to ensure the UI looks correct and the client-side logic is behaving as expected. Anthropic provides a **Claude DevTools extension for Chrome** that allows the CLI to interact directly with your running web application.

When the extension is installed and active, Claude gains the ability to:
- **Take Screenshots:** It can see if a button is misaligned or if a "Dark Mode" toggle actually changed the background color.
- **Inspect the DOM:** It can look at the HTML structure to find why a CSS selector isn't working.
- **Read Console Logs:** It can identify JavaScript runtime errors that don't appear in the terminal.
- **Interact with the Page:** It can click buttons, type into forms, and navigate through your app to verify a user flow.

To use this feature, you first install the extension from the Chrome Web Store. Once active, you can prompt Claude to perform visual checks. For example, after asking Claude to build the theme toggle mentioned in the previous section, you might follow up with:

`"Open the browser, go to localhost:5173, and verify that the theme toggle correctly changes the background to dark when clicked."`

Claude will then launch a controlled browser session (or connect to your existing one), perform the action, and report back. This "loop" is critical for university projects where a "passed" build in the terminal doesn't always mean a functional UI in the browser.

```masteryls
{"id":"6dc5dead-a8ef-49cd-84b4-6090fef358a7","title":"The Role of the Chrome Extension","type":"multiple-choice"}
Why would a developer use the Claude Chrome extension in conjunction with the Claude Code CLI?

- [ ] It is required to install Node.js and the Vite build tool.
  Actually, the extension isn't related to the installation of Node.js or Vite; those are handled via the terminal. The extension focuses on the browser environment.
- [ ] It allows the CLI to run Python scripts directly in the browser window.
  That is incorrect. Browsers run JavaScript, and the extension is used to help Claude see and interact with the web UI, not to execute Python code.
- [x] It provides the AI with visual context and the ability to debug client-side issues like console errors.
  Correct! The extension acts as the AI's "eyes" and "ears" inside the browser, allowing it to see the rendered page and inspect errors that only occur on the client side.
- [ ] It automatically deploys your application to a production server like AWS.
  Deployment to production is a separate process. The extension is designed for local development and debugging within your browser.
```


## Tips for Success

To get the most out of Claude Code, consider these strategies:

-   **Work in a clean Git state:** Always commit your changes before starting a session with Claude Code. Because the tool can edit files directly, you want to be able to use `git diff` to see exactly what it changed and `git restore` if it makes a mistake.
-   **Be specific but concise:** Instead of saying "Fix the bug," say "Fix the bug where the submit button doesn't disable after being clicked in `LoginForm.tsx`."
-   **Use the Agent's terminal access:** You can ask Claude to "Run the tests and fix any failures you find." This creates a loop where the AI identifies its own errors and corrects them before you even look at the code.
-   **Review the plan:** Claude will often explain what it intends to do before it starts writing. Read these plans carefully. If you see it heading in the wrong direction, you can interrupt and provide a correction.

## Common Challenges and Solutions

### Over-editing
Sometimes Claude might try to refactor more than you asked for.
-   **Solution:** Use a `.claudignore` file (similar to `.gitignore`) to prevent the agent from reading or modifying sensitive files or large directories like `node_modules` and `dist`.

### Token Limits and Cost
Since Claude Code sends file context to the API, very large projects can consume "tokens" quickly, leading to higher costs if you are using a pay-as-you-go tier.
-   **Solution:** Keep your components modular and small. This helps the AI focus on only the relevant parts of the code without needing to ingest thousands of lines of unrelated logic.

### Hallucinations in Commands
Occasionally, Claude might try to run a terminal command that doesn't exist on your specific Operating System (e.g., using a Linux command on Windows).
-   **Solution:** If a command fails, Claude usually sees the error message in the terminal and corrects itself. If it gets stuck, you can explicitly tell it: "I am on Windows, please use PowerShell commands."

## Summary

Claude Code is an agentic CLI tool that goes beyond simple code completion. By integrating directly with your terminal and file system, it can automate the boilerplate of setting up Vite applications and perform intelligent, multi-file updates to existing projects. While it is a powerful collaborator, it functions best when used alongside Git, allowing you to review and verify every change it makes to your codebase. As you progress through your CS 260 projects, using Claude Code can significantly speed up your development cycle, allowing you to focus more on design and architecture rather than syntax and configuration.

### External Resources
- [Anthropic Claude Code Documentation](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code)
- [Vite Documentation](https://vitejs.dev/guide/)