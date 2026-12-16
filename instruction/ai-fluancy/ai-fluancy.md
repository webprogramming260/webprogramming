
# AI Fluency

![aiFluency.jpg](aiFluency.jpg)

To transition from a casual user to a fluent AI partner, you should practice specific behaviors that improve the quality of the AI's output and your own understanding. These behaviors ensure that you are directing the tool toward a solution that meets your architectural needs rather than simply accepting a generic response.

The following table comes from an [Anthropic AI Fluency Index Study](https://www.anthropic.com/research/AI-fluency-index) that examined the use of AI across thousands of users and codebases. As you use AI make sure you intentionally explore the use of these behaviors and determine thier impact.

| Behavioral indicator | Example and Usage |
| :--- | :--- |
| **Iterates and refines** | If the AI provides a function that is too complex or doesn't quite fit, provide feedback:<br/> "Can you simplify this so it doesn't use any external libraries?" |
| **Clarifies goal before asking for help** | Start with the "big picture" before the specifics:<br/> "I'm building a Simon game and I need to track the sequence of colors. My goal is to store these in an array." |
| **Provides examples of what good looks like** | Share a snippet of your existing work:<br/> "Here is how I formatted my previous functions. Please use the same arrow function syntax for this new one." |
| **Specifies format and structure needed** | Request specific organization:<br/> "Give me the HTML structure first, then the CSS in a separate block, and finally the JavaScript." |
| **Sets interaction mode** | Use the AI as a teacher:<br/> "I want to learn. Don't give me the code yet; instead, give me three hints on how to solve this logic error." |
| **Communicates tone and style preferences** | Shape the response:<br/>"Write the code comments in a way that explains the logic clearly to a beginner developer." |
| **Identifies when AI might be missing context** | Provide environment details:<br/> "Note that I am working in a Vite environment, so use ES modules for the imports." |
| **Defines audience for the output** | Define a role:<br/>"I am a beginning JavaScript user. Explain this error message." |
| **Questions when AI reasoning doesn’t hold up** | Challenge the output:<br/> "You recommended using `var` here, but isn't `let` or `const` preferred in modern JavaScript? Why did you choose `var`?" |
| **Consults AI on approach before execution** | "Before we write any code, let's discuss the pros and cons of using a `switch` statement versus an `if/else` chain for this game logic." |
| **Checks facts and claims that matter** | Verify technical details:<br/> "You mentioned a `fetchPriority` attribute. Is that supported in all modern browsers, or do I need a fallback?" |


```masteryls
{"id":"a147b91f-6772-4eb7-93e5-ea06ba3a470d","title":"Clarifying Goals","type":"multiple-choice"}
You are working on a web application and want to use an AI assistant to help you write some code. According to the principles of AI fluency, which of the following prompts best demonstrates the practice of **clarifying your goal** before asking for specific help?

- [ ] "I'm getting a `TypeError: Cannot read property 'map' of undefined`. Can you explain what this error means and give me three hints on how to debug it?"
  Great job identifying a specific problem! However, this prompt is actually an example of **setting an interaction mode** (asking for hints) and **defining the audience** (asking for an explanation). To clarify your goal, you should provide the "big picture" of what you are trying to build before diving into the error itself.

- [ ] "Please write a JavaScript regular expression that validates an email address and returns true if it matches a standard format."
  This is a very clear and specific request, which is helpful, but it skips the "big picture" context. This is more of a transactional request for a snippet. To align with the **clarifying your goal** technique, you should first explain the broader context of your project, such as "I am building a user registration page and need to ensure valid data entry."
- [x] "I'm building a budget tracking app and I need to categorize expenses. My goal is to ensure that every transaction is linked to a specific user ID. How should I set up my data object?"
  That's exactly right! This prompt follows the recommended pattern of starting with the "big picture" (a budget tracking app) and stating the high-level objective (linking transactions to user IDs) before asking for specific implementation details. This helps the AI provide a solution that fits your specific architectural needs.- [ ] "Look at this `header` component I wrote for my blog. Can you write a `footer` component that uses the same naming conventions and CSS classes?"
  You are doing a great job of maintaining consistency in your project! However, this prompt is an example of **providing examples of what good looks like**. While useful, clarifying your goal involves explaining the broader purpose and functional requirements of the project before requesting specific code.
```


### Key techniques

1. **Staying in the conversation**: Treat your interaction as a dialogue rather than a one-off search query. If a suggested function doesn't work or you don't understand a specific line, don't just discard the output. Instead, provide the error message back to the AI or ask, "Can you explain why you used a `map` function here instead of a `forEach` loop?" This iterative process keeps the context alive and helps you learn the underlying logic.
2. **Questioning polished outputs**: AI is designed to be helpful and confident, even when it is wrong. Just because code is formatted beautifully and follows standard conventions doesn't mean it is bug-free or follows the best security practices. For example, if Copilot suggests a snippet for fetching data, you should critically ask: "Does this handle a 404 error correctly?" or "Is this library actually installed in my project?" Always verify "hallucinated" functions or deprecated syntax before committing the code.
3. **Setting the terms of the collaboration**: You are the lead developer and the "Architect of Record." You can and should dictate how the AI assists you. If you find yourself "tabbing" through suggestions without thinking, reset the terms of the chat: "I want to practice my CSS Grid skills. Give me a high-level strategy for this layout, but don't provide the actual CSS properties yet." By setting these boundaries, you ensure the AI serves your educational goals rather than just finishing the task for you.
