```markdown
# Security Policy

## Security Philosophy

Safe Skill Router is designed to remain a lightweight, instruction-only Agent Skill.

The project should not require persistent execution privileges simply to select another skill.

## Expected Architecture

The core router should remain:

- human-readable
- auditable
- Markdown-first
- dependency-free where practical
- free from mandatory background execution

## High-Risk Changes

Changes involving any of the following require additional scrutiny:

- executable scripts
- npm dependencies
- Python dependencies
- binaries
- MCP servers
- Claude Code hooks
- automatic installation
- shell startup modifications
- background services
- network execution
- credential access
- automatic execution of downloaded code

Such functionality should never silently replace the Markdown-only security model.

## Third-Party Skills

Safe Skill Router does not consider a third-party skill trusted merely because it:

- is public on GitHub
- has many stars
- appears in a marketplace
- is recommended by another AI agent

Users should inspect the permissions and execution model of third-party software before installation.

## Reporting a Vulnerability

Please avoid publishing sensitive exploit details in a public issue before the maintainer has had a reasonable opportunity to investigate.

Use GitHub's private vulnerability reporting feature when it is enabled for this repository.

## Scope

Security issues may include:

- instructions that cause unintended arbitrary code execution
- automatic installation without user approval
- credential exposure
- unsafe persistent hooks
- prompt-injection paths that bypass explicit approval
- unsafe handling of untrusted third-party skills

## Principle

When security and convenience conflict, the default behavior should favor explicit user control.
```
