```markdown
# Safe Skill Router

A lightweight, security-first Agent Skill router designed for **Claude Code**, **OpenAI Codex**, and compatible Agent Skills implementations.

Safe Skill Router helps an AI coding agent select the **smallest relevant set of installed skills** for the current task instead of unnecessarily loading multiple skill instructions into context.

## Why?

As an Agent Skills library grows, blindly loading skills can introduce:

- unnecessary context usage
- higher token consumption
- duplicated instructions
- conflicting guidance
- unnecessary tool usage
- larger attack surfaces

Safe Skill Router follows a simple principle:

> Load the minimum capability required for the task.

## Core Behavior

The router prefers:

| Task | Skills |
|---|---:|
| Simple task | 0 |
| Specialized task | 1 |
| Cross-domain task | 2 |
| Complex cross-domain task | Maximum 3 by default |

It starts narrow and only adds another skill when a genuinely missing capability is identified.

## Security First

Safe Skill Router is intentionally **Markdown-only**.

It does not require:

- npm packages
- Python packages
- binaries
- background services
- MCP servers
- SessionStart hooks
- shell startup modifications
- automatic package installation

The skill also instructs the agent not to automatically execute newly discovered third-party code.

## Skill Discovery

Safe Skill Router distinguishes between **discovery** and **installation**.

If no installed skill matches a task:

```text
Task
  ↓
Safe Skill Router
  ↓
Check installed skills
  ↓
No suitable skill
  ↓
Skill discovery
  ↓
Candidate review
  ↓
User approval
  ↓
Installation
```

A discovered skill is never considered trusted merely because it exists on GitHub or in a marketplace.

## Context Strategy

The router encourages agents to use:

```text
Search
→ Targeted Read
→ Edit
→ Test
```

instead of:

```text
Read everything
→ Load unrelated instructions
→ Reread files
→ Edit
```

It also prefers inspecting lightweight skill metadata before loading full skill instructions where the host agent supports this behavior.

## Example

User request:

> Make the dashboard sidebar animation smoother.

Expected routing:

```text
ui-animation
```

Not:

```text
ui-animation
frontend-design
security
backend
testing
database
documentation
...
```

If the task becomes:

> Redesign the sidebar and create premium animations.

The router may select:

```text
frontend-design
ui-animation
```

## Installation

### Claude Code

Place `SKILL.md` in:

```text
~/.claude/skills/safe-skill-router/SKILL.md
```

On Windows:

```text
C:\Users\<USERNAME>\.claude\skills\safe-skill-router\SKILL.md
```

### OpenAI Codex

Place `SKILL.md` in the appropriate Codex skills directory supported by your Codex installation.

Consult the current Codex documentation before installation because agent configuration and skill-loading behavior may evolve.

## Important Limitation

Safe Skill Router provides **routing instructions**, not an operating-system sandbox.

It cannot guarantee that a host agent excludes all installed skill metadata from its own context.

Actual token savings depend on:

- the host agent
- its Agent Skills implementation
- metadata loading behavior
- project size
- available tools
- task complexity

The router primarily reduces unnecessary **full skill loading, file reads, tool calls, and duplicated instructions**.

## Trust Model

When equivalent capabilities exist, the router prefers approximately:

```text
Official vendor
↓
Recognized security/developer organization
↓
Established open-source project
↓
Audited smaller project
↓
Unknown source
```

Popularity alone is not considered proof of safety.

## Design Goals

- Minimal context
- Minimal privileges
- Minimal execution
- Maximum relevance
- Explicit approval for risky actions
- Compatibility with the Agent Skills ecosystem

## Non-Goals

Safe Skill Router is not:

- a package manager
- an automatic skill installer
- an MCP server
- a background daemon
- a Claude Code hook
- a security sandbox
- a replacement for code review

## Contributing

Issues and pull requests are welcome.

Security-sensitive changes should preserve the project's core principle:

> No persistent or third-party code execution should be required merely to route skills.

See `SECURITY.md` before reporting security issues.

## License

MIT License. See `LICENSE`.
```
