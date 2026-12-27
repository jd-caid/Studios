# Easy Guide to the AI Skills

Skills are special instructions that help the AI handle different kinds of work.
You do not need to remember every skill. Just tell the AI what you want to achieve.

## Start here

> **When unsure, say:**  
> “Which skill should I use for this task?”

The `ask-matt` skill will suggest the simplest option.

## Common situations

| If you want to… | Say something like… |
|---|---|
| Improve an idea or make a decision | “Help me think this through.” |
| Turn an idea into a written plan | “Turn this into a spec.” |
| Break a big plan into smaller tasks | “Break this plan into tickets.” |
| Build a small feature or fix a bug | “Implement this with tests.” |
| Build a whole feature | “Implement this spec.” |
| Try a design before choosing it | “Make a quick prototype.” |
| Investigate a bug | “Diagnose this bug step by step.” |
| Check code before merging | “Review these changes.” |
| Summarize project decisions | “Update the project glossary or ADR.” |
| Continue work in a new chat | “Create a handoff for the next agent.” |
| Prepare a pull request | “Write a pull request description.” |

## Small everyday tasks

Use these for normal, focused requests:

- **Implement**: Build a small feature or change.
- **TDD**: Build the change test-first.
- **Diagnosing bugs**: Find the cause of a failing or unexpected behaviour.
- **Code review**: Check a diff for mistakes and missing requirements.
- **Prototype**: Quickly test what a design or interaction should look like.
- **Research**: Investigate a topic and save a reliable summary.

## Bigger tasks

For larger work, do the steps in this order:

1. **Grill or clarify** the idea.
2. **Create a spec** describing the complete result.
3. **Break it into tickets** if several sessions or people are involved.
4. **Implement** the work in small testable pieces.
5. **Review** the result.
6. **Create a pull request** or **handoff**.

Example:

> “Help me design and build a contact form. First clarify the requirements, then create a spec.”

## Simple rules

- Start with plain language; do not memorize skill names.
- One clear request is better than a long list of instructions.
- Use one skill for the current step instead of asking for everything at once.
- Ask for tests and a review for code changes.
- Do not use the project setup skill again unless the issue tracker or documentation layout changed.
- If a request is unclear, let the AI ask you a few questions first.

## Before using GitHub Issues

The repository is already configured for GitHub Issues and the project labels.
The setup information is in:

- `docs/agents/issue-tracker.md`
- `docs/agents/triage-labels.md`
- `docs/agents/domain.md`
