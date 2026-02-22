# Pastas

A Claude Code skill that provides ready-made prompt snippets ("pastas" — short for copypasta) for steering Claude through common software engineering workflows. Pick a pasta, paste it into your conversation, and get consistent, focused behavior from Claude.

## Install

Copy the `skills/pastas` folder into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills
cp -r skills/pastas ~/.claude/skills/pastas
```

## Usage

Invoke the skill in Claude Code with `/pastas`:

```
/pastas              # list all categories
/pastas research     # show research pastas
/pastas planning     # show planning pastas
/pastas testing      # show testing pastas
/pastas <topic>      # generate a pasta for any freeform topic
```

## Categories

| Category | Description |
|---|---|
| **research** | Deep-read and document a codebase |
| **planning** | Write and refine implementation plans |
| **implement** | Execute an approved plan |
| **refactor** | Restructure without changing behavior |
| **testing** | Write and improve tests |
| **review** | Review diffs and PRs for correctness |
| **debug** | Trace and fix issues |
| **corrections** | Course-correct when things go wrong |
| **general** | Universal directives |

## Custom Pastas

Pass any freeform topic to `/pastas` and it will generate a new snippet in the same terse, imperative style. One line, no fluff, direct.

## License

MIT
