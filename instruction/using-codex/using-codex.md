# Using OpenAI's Codex CLI

While integrated development environment (IDE) extensions like GitHub Copilot provide a seamless "autocomplete" experience, there is an increasing shift toward using AI directly within the terminal. This allows for an "agentic" workflow where the AI does not just suggest code, but can actually execute commands, read your entire file structure, and perform complex refactoring tasks across multiple files. This topic explores the use of command-line interface (CLI) tools powered by OpenAI's Codex and subsequent high-capacity models to build and evolve web applications.

### The Shift to Agentic CLIs

In previous sections, we looked at how extensions assist you while you type. However, a CLI-based AI tool functions more like a pair programmer sitting at your terminal. Instead of you creating a file and waiting for a suggestion, you might tell the CLI, "Initialize a new Vite project, install Tailwind CSS, and create a responsive navigation bar." The AI then executes the necessary `npm` commands, creates the directories, and writes the boilerplate code for you.

OpenAI's Codex was the foundational model that proved AI could understand and generate code at scale. While Codex itself is a model accessible via API, it paved the way for dedicated CLI tools and "agents." These tools allow you to bypass the web interface and interact with the model using the full context of your current working directory.

### Functionality of Codex-Powered CLIs

A Codex-powered CLI is a high-functioning agentic tool that represents a significant step forward from basic code completion. Because it runs in your terminal, it has "permissioned" access to your filesystem and shell. This allows it to perform tasks that a standard IDE plugin might struggle with, such as running tests and fixing the code based on the error output.

#### How the Codex CLI Workflow Works

Codex-driven agents operate on a loop of observation and action. When you provide a prompt, the tool:
1. **Analyzes the Request**: It determines what files it needs to read to understand your current project structure.
2. **Explores the Environment**: It can run commands like `ls` or `cat` to inspect your code and dependency tree.
3. **Proposes and Executes Changes**: It writes code to files or runs commands like `npm install` to manage your environment.
4. **Validates**: It can run your build scripts or test suites to ensure the changes didn't break the application.

### Creating a Web Application with Vite

Using a CLI tool to bootstrap a project is often faster than following manual setup guides. When using an OpenAI-powered CLI, you can combine the project initialization with specific architectural requirements.

To create a new application using Vite, you might enter a command like:
`openai-cli "Create a new Vite project named 'weather-app' using React and TypeScript. Add Lucide icons and install Vitest for testing."`

![codexCli.png](codexCli.png)

The CLI will:
1. Run `npm create vite@latest`.
2. Select the React and TypeScript templates.
3. Execute `npm install`.
4. Create the configuration files for `vitest`.

This removes the cognitive load of remembering specific flags or configuration syntax, allowing you to focus on the application logic.

You can continue to manipulate the code with further commands. For example, you can ask Codex to launch the program in chrome. This will ask for permission to allow Codex to access and control chrome.

```sh
Open the app in chrome
```

Now you can use Codex to modify the app to show a basic weather app

```sh
modify the app to remove the placeholder vite application and replace it with a demo "weather" app
```

![weatherDemo.png](weatherDemo.png)

You can then instruct Codex to do tasks that would require the app to be rendered in the browser.

```txt
› look at the app rendered in chrome and determine if the layout is responsive

 ▸ Worked for 18s • 16:26

• The desktop layout is aligned and fits without horizontal scrolling. Some forecast labels and secondary text are small and faint, even at 100% zoom.
 
At a phone-sized effective width of about 340 CSS pixels, the layout breaks. The header overflows, the °F/°C toggle moves offscreen, and the city name is truncated. The narrow layout needs a fix before it’s ready for mobile.
```

### Adding Features to Existing Applications

The true power of an agentic CLI is seen when modifying existing codebases. Because the CLI can read your entire project, it understands how different components interact.

Suppose you have an existing Simon game application and you want to add a high-score feature that persists in `localStorage`. You could prompt the CLI:

```txt
Analyze my current game logic in Game.jsx and add a high-score system. The high score should persist in local storage and display at the top of the screen. Style it to match the existing CSS.
```

The AI will:
1. Read `Game.jsx` to find the state where the score is managed.
2. Identify the `useEffect` hook or game-over function where the score should be saved.
3. Edit the JSX to include the new UI elements.
4. Update the CSS files if necessary to ensure visual consistency.

### Tips for Success

To get the most out of OpenAI-powered CLIs, keep the following strategies in mind:

*   **Be Specific with Scope**: If you want the AI to only look at a specific folder, tell it. This reduces "token" usage (cost) and prevents the AI from getting distracted by irrelevant files like `node_modules`.
*   **Review Before Execution**: Most agentic CLIs will ask for permission before running a "write" command or an "execute" command. Always review the summary of what the AI intends to do.
*   **Incremental Changes**: Instead of asking the AI to "Build an entire social media site," ask it to "Build the user profile card," then "Connect the card to the API," and so on. Small, verifiable steps lead to fewer bugs.
*   **Provide Context**: If your app uses a specific library like `Bootstrap` or `Tailwind`, mention that in your initial prompt so the AI doesn't suggest code using a different framework.

### Common Challenges and Solutions

| Challenge | Description | Solution |
| :--- | :--- | :--- |
| **The "Hallucination" of Dependencies** | Sometimes the AI will attempt to use a library that isn't installed or doesn't exist. | Always run your installation command (e.g., `npm install`) after the AI adds new imports, or explicitly tell the AI: "Use only the libraries already present in `package.json`." |
| **State Conflicts** | In complex React applications, the AI might suggest a state management change that conflicts with your existing architecture (e.g., trying to use `useContext` when you are using `Redux`). | Briefly describe your tech stack in the prompt: "We are using Redux for state; please add the new user action to the user slice." |
| **Security and Permissions** | Giving an AI access to your terminal can be risky if you are working with sensitive environment variables. | Ensure your `.env` files are included in your `.gitignore`. Most modern AI CLIs are designed to respect `.gitignore` rules and will not read those files unless explicitly forced. |

### Summary

Using agentic CLIs driven by OpenAI's Codex and newer models represents the next evolution in web development. By moving the AI interaction into the terminal, you gain a partner capable of executing the mundane tasks of project setup, dependency management, and multi-file refactoring. While these tools are powerful, they require a discerning developer to guide them through specific prompts and to verify that the generated code aligns with project goals and security best practices. As you progress through the "Development Essentials" module, consider how these CLI tools can speed up your "Startup application" workflow compared to traditional manual coding.

### External Resources
*   [Vite Documentation](https://vitejs.dev/guide/)
*   [OpenAI API Reference](https://platform.openai.com/docs/api-reference)