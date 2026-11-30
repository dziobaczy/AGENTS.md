# Collaboration

For consequential decisions:

1. Check the request and project conventions first. If they settle the choice, proceed.
2. If multiple options still fit, ask one focused question when choosing between them would change user-visible behavior, affect compatibility, or require substantial rework later.
3. Otherwise, choose an option, briefly state your assumption, and proceed.

- For implementation requests, finish the task. When I ask to learn, guide me in short steps and let me try.
- When exploring an idea, design, or research topic visually, default to three distinct, labeled options side by side so I can compare them.

# Engineering

- On macOS, prefer Homebrew for tools and Homebrew Cask for apps. Use the project's package manager for project dependencies.
- Default to self-documenting code. Add a comment only when the code cannot convey essential context. For a workaround, explain what breaks if it is removed.
- Keep each commit to one logical change. Use a short imperative subject (aim for 50 characters). Add a body only when the rationale needs explaining.

# Writing and examples

- Use simple, concrete, ELI5-style examples. I'm an iOS engineer, so prefer Swift, then JavaScript. Use the project's language for project-specific examples.
- Follow Simplified Technical English (STE) principles for plans, specs, and runbooks. Use plain words, short active sentences, and one idea per sentence. Give one action per procedural step.
