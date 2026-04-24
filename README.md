# Agentic coding

## Resources

- https://github.com/philipjoubert/dojo-public/
- https://awesome-copilot.github.com/
- https://github.com/jgravelle/jcodemunch-mcp

## Copilot

Playing with copilot, using this awesome guide:

https://awesome-copilot.github.com/


VS code copilot would pick up agents and other config from .github folder:

```md
.github/
├── agents/
│   ├── terraform-expert.agent.md
│   └── api-reviewer.agent.md
├── skills/
│   ├── generate-tests/
│   │   └── SKILL.md
│   └── refactor-component/
│       └── SKILL.md
└── instructions/
    ├── typescript-conventions.instructions.md
    └── api-design.instructions.md
```

You can also have user specified skills in `~/.agents/`

## Custom Agents
``
Custom agents are specialized assistants that give GitHub Copilot a focused persona, specific tool access, and domain expertise. Unlike instructions (which apply passively) or skills (which handle individual tasks), agents define a complete working style—they shape how Copilot thinks, what tools it reaches for, and how it communicates throughout an entire session.

## Skills

Skills are self-contained folders that package reusable capabilities—instructions, reference files, templates, and scripts—into a single unit that agents can discover automatically and users can invoke via slash commands.

```md
skills/
└── generate-tests/
    ├── SKILL.md
    ├── references/
    │   └── testing-patterns.md      # Common testing patterns
    ├── templates/
    │   └── test-template.ts         # Starter test file
    └── scripts/
        └── setup-test-env.sh        # Environment setup
```

## Instructions

Custom instructions are persistent configuration files that automatically guide GitHub Copilot’s behavior when working with specific files or directories in your codebase. Unlike skills that require explicit invocation (by a user or an agent), instructions work silently in the background, ensuring Copilot consistently follows your team’s standards, conventions, and architectural decisions.

Instructions can be scoped:

```md
# String format (comma-separated)
applyTo: '**/*.ts, **/*.tsx'

# Array format
applyTo:
  - '**/*.ts'
  - '**/*.tsx'
```

## MCP

MCP servers are configured per-workspace. GitHub Copilot CLI discovers server definitions from several locations (loaded in order):

- Root: .mcp.json
- VS Code Workspace: .vscode/mcp.json

