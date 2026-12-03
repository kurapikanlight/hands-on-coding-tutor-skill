# Hands-On Coding Tutor

An agent skill for learning any programming language or framework by writing the code yourself. The tutor explains concepts and APIs, reviews your attempts, and gives hints or a small, explained code snippet when you ask.

## Install

- **Codex** — Give your agent the GitHub URL of the [skill folder](skills/hands-on-coding-tutor/) and ask it to install the skill using its skill installer.
- **ChatGPT** — Download the [skill file](skills/hands-on-coding-tutor/SKILL.md) and upload it from **Plugins → Skills → Add → Upload from your computer**, if your workspace supports skill uploads.
- **Other agents** — Use the client's Agent Skills installer, if available. With a client that can read instructions but has no skill installer, attach the skill file as instructions for that session.

Pasting a GitHub link shares the source location. Installation depends on what the agent's client supports.

## Start or resume a lesson

Try “Use Hands-On Coding Tutor to help me build a Rust CLI one step at a time.” For a small code example, ask “Show me the smallest snippet that unblocks my current step and explain each function.”

The tutor keeps a `TUTOR_PROGRESS.md` file in your project with verified checkpoints, the current exercise, and the next action. To resume in a new chat, open the same project and ask the tutor to continue. If the new agent cannot access the project, attach the checkpoint and any code it needs to inspect. In a chat-only environment that offers persistent notes, the tutor can use a project-specific note instead.
