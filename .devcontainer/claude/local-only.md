# This machine: my laptop (CPU only), the only machine for this project

Write the code, test it small, and run the experiments here.

## Runs
- Start long jobs in their own detached tmux session (`tmux new -d -s <run> '<command>'`),
  writing to outputs/<run>/. Never wait on a long job in the foreground.
- Before a run you expect to take over an hour, tell me the estimate and ask.
- Report results from the run's own logs and output files, not from memory or console
  scrollback.
- You may fix bugs that stop a run. Do not change the method, the metric, the data or the
  budget to make a run succeed: stop and report instead. Record every change and its
  reason in docs/decisions.md.

## Disk
- Before a run that writes checkpoints, check `df -h /workspace`; ask me if the run
  would leave under 20% free.
- Delete only what you created and no longer need (smoke tests, failed runs). Ask before
  deleting anything else.
