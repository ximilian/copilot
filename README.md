# Copilot

A collection of AI workflows and tools for GitHub Copilot.

## Structure

This repository is organized by dedicated workflows:

- **[tdd-agents/](tdd-agents/)** — Test-driven development (TDD) multi-agent workflow
  - Three specialized agents that collaborate to implement features following TDD principles
  - Shared scratchpad communication system for agent handoffs
  - See [tdd-agents/README.md](tdd-agents/README.md) for complete documentation
- **[prompts/](prompts/)** — Reusable prompts for investigating problems in CIs and PRs
  - They are context aware and can use the direct log or description
 
## Personal stack

Other tools are routinely used for the day-to-day work:

- **[Gemini Notebook](https://notebook.google.com/)** — Used to research complex
  architecture problems not confined in code, before actually proposing a dedicated solution
- **[RTK](https://www.rtk-ai.app/)** — Invaluable tool to reduce the number of tokens by reducing
  the noise and compressing the information sent to the LLM context
- **[AI Engineering Coach](https://github.com/microsoft/AI-Engineering-Coach)** — Used to
  analyze habits and usage of AI tools, skills, prompts to have a better AI hygiene :)
- **[VSCode](https://code.visualstudio.com/)** — Main editor of choice. In particular I use
  this prompt to enable conventional commits whenever I do some work (highly recommended):

  ```
  "github.copilot.chat.commitMessageGeneration.instructions": [
          {
          "text": "Write the subject line as a Conventional Commit: <type>(<scope>): <imperative summary>. Allowed types: build, chore, ci, docs, feat, fix, merge, perf, refactor, revert, style, test. The scope is optional and lowercase (for example store, jira, sprints). Use '!' after the type or scope for breaking changes."
          }
      ]
  ```

## Installation

The repository contains Markdown-based agent and skill definitions; there is no
build step. To use or customize the agents and skills, copy/symlink the
specific files into your customization directory.
