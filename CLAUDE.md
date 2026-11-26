# myproject

@.devcontainer/claude/container.md

## The project
<!-- What this is, the question it answers, and what "done" looks like. A paragraph. -->

## Layout
- `src/myproject/`: the package. Code that runs goes here, not in loose scripts or notebooks.
- `tests/`: pytest.
- `docs/decisions.md`: decisions and their reasons, newest first.
- `outputs/`: everything a run writes. Not committed.

## How I work
- Start each task (the step I ask for) from my latest main, on its own branch:
  `git fetch origin && git switch -c <topic> origin/main`. Never commit on main.
- I review in magit, one commit per task: put all of the task's changes, decisions.md
  included, in a single commit. As you fix things or act on my review, `git commit --amend`
  it rather than adding commits. The message says what and why; no unrelated reformatting or
  renames.
- Never amend or rebase a commit that is in `origin/main`: I have merged it. Work that
  follows on goes in a new task.
- Before each commit or amend: `pytest` and `pyright` pass, and the files you changed are
  formatted (`isort <files> && yapf -i <files>`; settings in pyproject.toml).
- Prefer simple, readable code to clever or general code. Add no abstraction, option or
  dependency the task does not need.
- If the task is ambiguous or the plan has to change, ask rather than guess. Record agreed
  decisions in docs/decisions.md.
