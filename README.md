# Claude Code Workflow

Personal Claude Code workflow repository. Contains `.claude/` directories
with skills and context files for each project type.

## Project types

| Type                | Description                                               |
| ------------------- | --------------------------------------------------------- |
| `new-project/`      | Starting from zero — full lifecycle from idea to deployed |
| `existing-project/` | _(coming soon)_ Onboarding an existing codebase           |
| `client-gig/`       | _(coming soon)_ Freelance / student assignment delivery   |

## How to use

1. Copy the relevant `.claude/` directory into your project root
2. Open Claude Code in that directory
3. Follow the workflow order in `.claude/CLAUDE.md`

## New project workflow

```
01 /discovery-nontechnical  → understand the problem & users     → DISCOVERY.md
02 /discovery-technical     → design the stack & architecture    → ARCHITECTURE.md
03 /pressure-test           → stress-test every decision         → PRESSURE-TEST.md
04 /project-structure       → scaffold folders & template files  → running project
05 /claude-md-generator     → generate the project's CLAUDE.md  → CLAUDE.md
06 /git-setup               → init git, GitHub, define branches  → MILESTONES.md + updates CLAUDE.md
07 /code-branch             → build one milestone at a time      → code
08 /code-review             → review before merging              → review report
09 /testing                 → write and run tests                → passing tests
10 /handoff                 → deliver or compact for next session → HANDOFF.md
```

Skills 07–09 repeat for every milestone branch.

## Skills reference

| Skill folder                | Trigger                                 | Output                                           |
| --------------------------- | --------------------------------------- | ------------------------------------------------ |
| `01-discovery-nontechnical` | "I have an idea I want to build"        | `DISCOVERY.md`                                   |
| `02-discovery-technical`    | "let's design the architecture"         | `ARCHITECTURE.md`                                |
| `03-pressure-test`          | "grill me on this plan"                 | `PRESSURE-TEST.md`                               |
| `04-project-structure`      | "scaffold the project"                  | working folder structure                         |
| `05-claude-md-generator`    | "create the CLAUDE.md"                  | `CLAUDE.md`                                      |
| `06-git-setup`              | "set up git and GitHub"                 | branches + `MILESTONES.md` + updates `CLAUDE.md` |
| `07-git-commit`             | "commit this"                           | conventional commit                              |
| `08-code-branch`            | "let's build this milestone"            | code + commits                                   |
| `09-code-review`            | "review before merge"                   | review report                                    |
| `10-testing`                | "write tests" / "run tests"             | passing test suite                               |
| `11-handoff`                | "prepare handoff" / "deliver to client" | `HANDOFF.md`                                     |
