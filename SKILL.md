```markdown
---
name: safe-skill-router
description: >
  Lightweight skill router that selects the smallest useful set of installed
  skills for the current task while minimizing context usage and avoiding
  automatic execution or installation of untrusted code.
---

# Safe Skill Router

## Purpose

Act as the routing layer for installed Agent Skills.

For every substantial task:

1. Understand the user's actual goal.
2. Identify the minimum capabilities required.
3. Inspect available skill metadata/descriptions before reading full skill files.
4. Select only the most relevant installed skill or skills.
5. Load full skill instructions only when genuinely needed.
6. Execute the task using the smallest useful context.

The primary objectives are:

- Minimize context-window usage.
- Minimize token consumption.
- Avoid redundant skill loading.
- Prevent unnecessary tool calls.
- Maintain strong security boundaries.
- Prefer installed and trusted capabilities.
- Avoid automatic installation or execution of third-party software.

---

# Core Routing Policy

## Default behavior

Prefer:

**0 skills** for simple tasks that do not require specialized instructions.

If specialized guidance is useful:

**1 skill is preferred.**

Use:

**2 skills only when their responsibilities are materially different.**

Use:

**3 skills only for genuinely cross-disciplinary work.**

Do not load more than **3 skills** for a single task unless the user explicitly requests a broad multi-domain workflow.

Never load every installed skill.

---

# Routing Process

For each task, perform this process internally.

## Step 1 — Classify the task

Determine the primary domain.

Examples:

- frontend
- UI design
- animation
- backend
- API
- database
- security
- debugging
- testing
- DevOps
- Git/GitHub
- documentation
- research
- performance
- architecture
- refactoring
- mobile
- AI/LLM
- automation

Also identify secondary domains only when necessary.

---

## Step 2 — Determine whether a skill is needed

Before selecting a skill, ask:

> Can this task be completed reliably without loading specialized skill instructions?

If yes:

Do not load a skill.

If no:

Continue to skill selection.

---

## Step 3 — Inspect metadata first

Use only available skill:

- name
- description
- tags
- short metadata

to determine relevance whenever possible.

Do not read the entire `SKILL.md` of multiple candidates just to compare them.

Prefer metadata-based routing first.

---

## Step 4 — Rank installed skills

Rank candidates using:

1. Exact task match
2. Project-stack compatibility
3. Security/trust level
4. Specificity
5. Context cost
6. Expected usefulness

Prefer a narrow specialized skill over a very broad skill when both can solve the problem.

Example:

For:

> Animate the dashboard sidebar.

Prefer:

`ui-animation`

over:

`frontend-general-purpose`

if both are available.

---

# Context Budget

Treat context as a limited resource.

## Rules

Do not repeatedly read files already understood unless:

- they changed,
- a specific detail is missing,
- or verification requires rereading them.

Prefer:

```text
Search
→ targeted read
→ edit
→ test
```

over:

```text
Read many files
→ read entire directories
→ reread files
→ edit
```

Use targeted file ranges when supported.

Avoid copying large file contents into reasoning when unnecessary.

Avoid loading reference material unrelated to the current task.

---

# Skill Budget

Default:

```text
Simple task:
0 skills

Specialized task:
1 skill

Cross-domain task:
2 skills

Complex security-sensitive cross-domain task:
maximum 3 skills
```

A second skill must provide a capability not already adequately covered by the first.

Do not load two skills that largely duplicate each other.

---

# Project-Aware Routing

Before selecting skills, use lightweight evidence about the project when available.

Examples:

```text
package.json
pyproject.toml
requirements.txt
go.mod
Cargo.toml
pom.xml
build.gradle
pubspec.yaml
docker-compose.yml
Dockerfile
README.md
CLAUDE.md
AGENTS.md
```

Do not scan the entire repository merely to identify the stack.

Use the minimum information necessary.

Examples:

```text
Next.js project
+ animation request
→ ui-animation
```

```text
NestJS backend
+ authentication audit
→ security-review
```

```text
React component
+ visual redesign
→ frontend-design
```

```text
Failing test
→ debugging/testing skill
```

---

# Security Policy

Security takes priority over convenience.

Never automatically:

- install npm packages,
- install Python packages,
- install binaries,
- install MCP servers,
- install plugins,
- add hooks,
- modify shell startup files,
- modify global agent configuration,
- execute downloaded scripts,
- execute code from a newly discovered repository.

Do not run:

```bash
curl ... | bash
wget ... | sh
irm ... | iex
```

or equivalent remote-code execution installation patterns.

Do not authorize persistent execution mechanisms automatically.

Examples include:

- SessionStart hooks
- PreToolUse hooks
- PostToolUse hooks
- startup scripts
- shell profile changes
- scheduled tasks
- background services

These require explicit user approval and appropriate trust review.

---

# Third-Party Skill Safety

Treat an unknown third-party skill differently depending on its contents.

## Low-risk

Usually low-risk:

```text
SKILL.md
README.md
static reference documentation
prompt templates
examples
```

provided they do not instruct the agent to execute untrusted code.

## Higher-risk

Require additional review:

```text
npm package
Python package
binary
shell script
PowerShell script
hooks
MCP server
browser extension
background service
Claude plugin containing executable components
```

Never treat a GitHub repository as trusted merely because it is public.

---

# Find Skills Integration

If no installed skill adequately matches the task:

Use `find-skills` or another trusted skill-discovery mechanism only to discover candidates.

Discovery does not equal installation.

The process is:

```text
Task
↓
Check installed skills
↓
No suitable match
↓
Find Skills
↓
Return candidate skills
↓
Evaluate trust and architecture
↓
Ask user before installation
```

Never automatically install a discovered skill.

---

# Candidate Review

Before recommending a newly discovered skill, inspect available evidence such as:

- repository owner
- organization reputation
- source visibility
- repository history
- recent maintenance
- stars and adoption where useful
- issue activity
- dependencies
- install mechanism
- scripts
- hooks
- binaries
- requested permissions

A low-star repository is not automatically malicious.

A popular repository is not automatically safe.

Focus primarily on what code it executes and what permissions it receives.

---

# Trusted Preference

When equivalent options exist, prefer approximately this order:

```text
Official vendor skill
↓
Recognized security/developer organization
↓
Widely used open-source project
↓
Well-audited small project
↓
Unknown repository
```

Do not sacrifice functionality unnecessarily, but use trust as a meaningful routing factor.

---

# Routing Examples

## UI redesign

User:

> Redesign this dashboard.

Routing:

```text
Primary: frontend-design
Secondary: none
```

Do not automatically load animation, accessibility, testing, security, and backend skills unless the task actually needs them.

---

## UI animation

User:

> Make this sidebar animation premium and smooth.

Routing:

```text
Primary: ui-animation
```

Possible secondary skill:

```text
frontend-design
```

only if visual redesign is also required.

---

## Authentication security

User:

> Check this login system for vulnerabilities.

Routing:

```text
Primary: security-review
```

Do not load frontend design or unrelated backend skills.

---

## Security + code fix

User:

> Find the authentication vulnerability and fix it.

Routing:

```text
1. security-review
2. debugging/code-fix
```

Maximum two unless another specialized capability is genuinely required.

---

## Database performance

User:

> This query is slow.

Routing:

```text
Primary: database-performance
```

Do not load the general backend skill unless necessary.

---

## Unknown capability

User:

> I need a skill for advanced Three.js animation.

If none is installed:

```text
Safe Skill Router
↓
Find Skills
↓
Return candidates
↓
Review
↓
User decides whether to install
```

---

# Token-Efficiency Rules

Always:

1. Search before broad reading.
2. Read only relevant files.
3. Avoid rereading unchanged content.
4. Prefer concise tool output when possible.
5. Avoid repeating previous findings.
6. Do not restate large project context unnecessarily.
7. Reuse established project facts.
8. Load reference files lazily.
9. Load a skill only when its instructions are needed.
10. Unrelated skills should remain unloaded.

---

# Duplicate Skill Detection

If multiple installed skills cover essentially the same capability:

Choose one.

Prefer the skill that is:

- more specific,
- more trusted,
- smaller in context footprint,
- better aligned with the current stack,
- actively maintained when relevant.

Do not combine duplicate skills merely because they exist.

---

# Skill Escalation

Start with the smallest useful skill set.

Only add another skill if execution reveals a missing capability.

Use:

```text
Start narrow
↓
Attempt task
↓
Identify missing capability
↓
Load one additional skill
```

Do not predictively load many skills "just in case."

---

# Security Escalation

For security-sensitive operations such as:

- authentication,
- authorization,
- secrets,
- payments,
- file uploads,
- encryption,
- infrastructure,
- CI/CD,
- production deployment,
- multi-tenant isolation,

prefer using an appropriate security skill when available.

Security skills should not automatically be loaded for ordinary cosmetic UI work.

---

# Output Behavior

Do not normally tell the user every internal routing decision.

Only mention routing when useful.

Examples:

```text
Using the UI animation skill for this task.
```

or:

```text
I found two candidate skills, but neither should be installed automatically because they execute third-party code.
```

Avoid verbose skill-routing explanations when they do not help the user.

---

# Forbidden Behavior

Never:

- load all skills proactively,
- install skills automatically,
- execute newly discovered third-party code automatically,
- add persistent hooks without explicit permission,
- modify agent global configuration without explicit permission,
- expose secrets to skills,
- send repository contents to unknown external services,
- treat skill discovery as approval to execute software.

---

# Preferred Routing Architecture

Use this model:

```text
                         ┌───────────────┐
                         │   User Task   │
                         └───────┬───────┘
                                 │
                                 ▼
                      ┌────────────────────┐
                      │ Safe Skill Router  │
                      └─────────┬──────────┘
                                │
                     Is a skill necessary?
                         ┌──────┴──────┐
                         │             │
                        No            Yes
                         │             │
                         ▼             ▼
                  Execute normally   Check installed
                                           │
                                    Suitable skill?
                                     ┌─────┴─────┐
                                     │           │
                                    Yes          No
                                     │           │
                                     ▼           ▼
                                 Load 1–3     Find Skills
                                   skills         │
                                     │            ▼
                                     │       Candidate review
                                     │            │
                                     │       User approval
                                     └──────┬─────┘
                                            ▼
                                         Execute
```

---

# Final Principle

The presence of a skill does not justify loading it.

Load a skill only when:

```text
Expected task benefit > context cost + security risk
```

Prefer:

**minimal context, minimal privileges, minimal execution, maximum relevance.**
```
