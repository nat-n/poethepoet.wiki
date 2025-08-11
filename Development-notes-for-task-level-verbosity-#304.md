The following is an extract from notes I took as part of the [refactor of how IO is implemented](https://github.com/nat-n/poethepoet/pull/304) to support task level verbosity, which may serve as a useful reference in future.

### There are three kinds of output from poethepoet:

1. Output from poe for displaying docs, this should normally go to stdout
2. Output from poe when running tasks, this should normally go to stderr
3. Output from tasks (subprocesses), stdout may be captured but is usually untouched, stderr is untouched

### Influences on verbosity:

1. `tool.poe.verbosity`
2. `task.verbosity`
  - overrides `tool.poe.verbosity` for a single task, and for any "child tasks" e.g. inline tasks in sequence or switch, or tasks run as deps
  - tasks that inherit task level verbosity from a parent my override it themselves
3. `verbosity_offset` in PoeIO is set programatically from the plugin OR by CLI -v[v] -q[q]
  - sets a verbosity modifier that's added to the verbosity in any context
  - modifies verbosity relative to the previous baseline in that context

### Types of UI printing
#### without task
  - print_version for --version
  - print help for --help or no args
  - print help for error (config or invocation)
  - print help for wrong invocation error
  - print argparse errors for global args
  - print completions script

#### with task
  - print_action
  - print_error from ExecutionError
  - print help for wrong invocation error
  - print argparse errors for task args
  - print warning in task

#### with task but not task related
  - print warning in PoeExecutor or RunContext etc
  - POE_DEBUG outputs