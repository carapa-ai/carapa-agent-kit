# Worktree Setup, Teardown and After-Merge Contract

Read this before creating, changing, or manually validating worktree hooks or
the after-merge hook.
This reference supplies the CarapaBox contract even when the project sandbox
cannot access the CarapaBox repository. Do not ask the user for runner source
merely because it is absent from the project checkout.

## Invocation and environment

CarapaBox runs the hook from the selected worktree's root, inside the selected
sandbox service (normally `agent`), using:

```sh
sh .agent/worktree-setup.sh
# or
sh .agent/worktree-teardown.sh
```

`.agent/after-merge.sh` runs in the default checkout instead; its differences
are listed under [After-merge hook](#after-merge-hook).

- No positional arguments are passed: `$#` is zero. Do not expect `$1` to be
  a path, branch, action, or main checkout.
- Use POSIX `sh` syntax. A Bash shebang does not select Bash because the runner
  explicitly invokes `sh`. If Bash is necessary and available, use a POSIX
  wrapper that explicitly invokes a separate Bash helper.
- Only file presence is checked (`-f`); an executable bit is not required.
  Missing hooks are skipped. The copy in the target worktree is used, so
  uncommitted hook edits in a different checkout are not automatically present.
- Hooks run synchronously without a TTY. Return after bounded provisioning or
  cleanup; do not leave a foreground development server waiting indefinitely.
- The normal container environment is available, augmented with the variables
  below. The runner does not source the project's `.env` or inherit variables
  exported only in an agent's separate interactive shell.

| Variable | Contract |
| --- | --- |
| `WT_PATH` | Absolute worktree path **inside the sandbox**, also the hook CWD. Not set for the after-merge hook. |
| `WT_BRANCH` | Branch supplied to the lifecycle operation. |
| `WT_SLUG` | Branch lowercased, runs outside `[a-z0-9_]` replaced by `_`, leading/trailing underscores removed, then truncated to 40 characters. This is not a collision-free ID. |
| `WT_ACTION` | Setup: `add`, `reuse`, or `reset`. Teardown: `remove`, `reset`, or the branch cleanup action such as `merge`, `archive`, or `cleanup`. After-merge: `after_merge`. |
| `PROVISION_*` | Optional operator-provided provisioning variables, forwarded through environment rather than positional arguments. Their names and requirements are project-specific. |

Branch operations additionally supply `WT_BASE_BRANCH` and `WT_COMMIT_MESSAGE`;
ordinary worktree add/remove/reset do not. There is no provided main-checkout
variable. If needed, discover it with `git worktree list --porcelain` and handle
its path correctly; do not assume `../..` or a fixed `/workspace` layout.

Provisioning values come from the CarapaBox process environment (highest
priority), provisioner files under `/etc/carapa-box` (project overrides global),
and stack `.env` values as a compatibility fallback. The operator can relocate
the provisioner directory with `CARAPA_BOX_PROVISIONER_ENV_DIR`. Do not copy
provisioning secrets into repository files, logs, or command arguments. Manual
agent-shell execution does not automatically receive this provisioning overlay.

## Execution timing

| Operation | Order |
| --- | --- |
| Fresh worktree add | Create checkout → provision configured shared-file symlinks → setup with `WT_ACTION=add` → synchronize optional nginx preview and write `.preview-url` (see [nginx preview](#per-worktree-nginx-preview-nginx-sidecar-stacks-only)). |
| Reuse of an existing tracked worktree | Re-provision configured symlinks → setup with `WT_ACTION=reuse` → refresh optional preview. |
| Reset of an existing worktree | Teardown with `WT_ACTION=reset` → reset/clean checkout → re-provision symlinks → setup with `WT_ACTION=reset` → refresh optional preview. If reset creates a missing worktree, there is no prior teardown. |
| Removal or branch cleanup | Teardown while worktree files and CWD still exist → remove the worktree. Strict teardown failure blocks removal. |
| Task branch merge | Linked-repository pre-merge and merge hooks → merge into the default checkout → `.agent/after-merge.sh` in the default checkout (see [After-merge hook](#after-merge-hook)) → teardown with `WT_ACTION=merge` → remove the worktree → optional push. |

These are worktree lifecycle hooks, not per-stage entry/exit hooks or stack
`before-start.sh`/`after-stop.sh` hooks. Do not assume teardown runs after every
agent or browser session. Keep preview launcher/session cleanup explicit.
Setup must tolerate reuse and partial previous execution. Teardown must tolerate
already-absent resources and affect only resources owned by this worktree.
Configured shared files may be symlinks: inspect before writing so provisioning
does not accidentally change the main checkout's `.env` or another shared file.
Do not require a newly generated `.preview-url` during setup; it is written later.

## After-merge hook

`.agent/after-merge.sh` is optional and is the only one of these hooks that
runs in the default checkout. Use it for steps that merged changes need there,
such as migrating the development database or building ignored assets. It
differs from setup and teardown:

- CarapaBox runs `sh .agent/after-merge.sh` once per task merge, after the
  branch landed on the base branch (also when an existing branch had nothing
  left to merge) and before worktree teardown, in worktree and branch checkout
  mode. It does not run when the merge is refused or fails, or when a task is
  archived or discarded.
- CWD is the repository root of the default checkout, and the default
  checkout's copy of the script runs: the merged version, also for task
  worktrees created before the hook existed.
- Environment: `WT_ACTION=after_merge`, `WT_BRANCH`, `WT_SLUG`,
  `WT_BASE_BRANCH` and `PROVISION_*`. `WT_PATH` is not set. No positional
  arguments.
- It is always best-effort: a failure never undoes the merge and never blocks
  cleanup or the push, and `WORKTREE_HOOKS_STRICT` does not apply.
- The run is stopped after 300 seconds. The operator can change that with
  `AFTER_MERGE_HOOK_TIMEOUT_SECONDS` in the stack `.env`.
- The result is returned to the caller as `afterMerge` (`present`, `ok` and the
  last 2000 characters of output). Do not rely on anyone seeing it: write a
  timestamped log to an ignored path, print the failing step and exit nonzero.

Write the script so that it:

- refuses to run unless CWD is the default checkout (the first entry of
  `git worktree list --porcelain`), so a run from a task worktree cannot touch
  shared data by mistake;
- can run twice in a row without harm and tolerates having nothing to do;
- clears inherited overrides that could redirect it to a test or worktree
  resource, for example an `APP_ENV` or test-database variable;
- leaves no untracked or modified tracked file in the default checkout: that
  blocks every later merge;
- stays well inside the time limit.

Do not put post-merge steps into `worktree-teardown.sh`. Teardown runs the task
worktree's copy of the script, also runs when a task is archived or reset, and
can be made strict by the operator.

Validate with `sh -n`, a run from a task worktree (it must refuse) and, when
authorized, a run of the worktree's copy with the default checkout as CWD. The
script is not in the default checkout before its own merge, so the first real
evidence is its log entry after that merge. An older CarapaBox skips the file
silently: no log entry after a merge means the controller needs an upgrade.

## Per-worktree nginx preview (nginx-sidecar stacks only)

This applies only when the project's sandbox stack has an `nginx` sidecar
service. Without one, there is no per-worktree preview: use
`.agent/start-browser.sh` or the project's test launcher instead.

- The operator enables it per stack with `nginx-wt.conf.tmpl` and a writable
  `nginx-wt/` directory mounted at `/etc/nginx/conf.d/wt`. Both are stack files
  the sandbox cannot see. The template's server `root` must match this
  project's repository path; only `__BRANCH__` and `__PORT__` are substituted.
- When enabled, CarapaBox writes `http://nginx:<port>/` (port 8081–8980) to the
  worktree's `.preview-url` and the `sandbox_worktree` response carries
  `preview_port=<port>`; CarapaBoard adds that URL to the task prompt. The main
  checkout has no `.preview-url`; its site is `http://nginx/`.
- `.preview-url` must be gitignored.
- Evidence it works: a `.preview-url` in a Board-created worktree that serves
  that worktree's code (for example a page changed only there). Without that
  evidence, report the preview as unverified operator configuration; do not
  claim it is missing or working.

## Shared resources

A worktree isolates tracked code only. Identify what every worktree shares with
the main checkout and with other worktrees: databases and other services named
in `.env`, packages linked from outside the repository (for example Composer
`path` repositories with `symlink: true`, `npm link`, workspace symlinks), and
uploads or storage that setup links. A shared database is acceptable; do not
add per-worktree databases unless the user asks. Record each shared resource in
a project rule: changes to it take effect for the main checkout and every
running task at once, and edits to a linked package land in that package's own
repository, not in the task's diff or merge.

## Failure and validation

Exit zero on success and nonzero on failure. Output is captured and logged;
setup/teardown need no special stdout or JSON format. Failures are best-effort
by default, so a successful lifecycle tool response alone does not prove setup
succeeded. Operator stack setting `WORKTREE_HOOKS_STRICT=1` (also `true`, `yes`,
or `on`, case-insensitive) makes failures fatal. Do not silently change that
setting. The hook runner defines no timeout for setup and teardown (the
after-merge hook has one, see above); bound network operations and readiness
waits in project helpers.

Validate shell syntax with `sh -n`. In an authorized disposable checkout, use
the actual lifecycle tool when available. Otherwise emulate the invocation from
that checkout with explicit non-secret coordinates, for example:

```sh
WT_PATH="$PWD" WT_BRANCH=setup-smoke WT_SLUG=setup_smoke WT_ACTION=add \
  sh .agent/worktree-setup.sh
WT_PATH="$PWD" WT_BRANCH=setup-smoke WT_SLUG=setup_smoke WT_ACTION=reuse \
  sh .agent/worktree-setup.sh
WT_PATH="$PWD" WT_BRANCH=setup-smoke WT_SLUG=setup_smoke WT_ACTION=remove \
  sh .agent/worktree-teardown.sh
```

Use coordinates that match the disposable checkout and inspect its hooks before
running them. Supply required provisioning variables only through an authorized
source; if unavailable, report that specific validation prerequisite. Check
observable readiness, repeated setup, and repeated cleanup. Manual execution
validates script behavior, not CarapaBox's symlink, preview, or Git lifecycle.
Do not run destructive worktree reset/removal merely to test documentation.

## Maintainer source pointers

Contract checked against CarapaBox source on 2026-09-07; the after-merge hook
on 2026-12-03 (commit 14b0087):

- `src/tools/register.ts`: `runWorktreeHook`, `runWorktreeSetup`,
  `runWorktreeTeardown`, `runAfterMergeHook`, `afterMergeHookTimeoutSeconds`,
  `buildProvisionEnv`, `worktreeSlug`, `strictWorktreeHooksEnabled`, and
  `sandbox_worktree` / `sandbox_branch` callers.
- `src/compose/client.ts`: `execInService` (container shell/environment transport).
- `docs/git-worktrees.md`: Worktree Hooks and Provisioning environment.

These are maintainer pointers, not required files in the agent's project.
Additional linked-repository commit/inspect/pre-merge/merge hooks have separate
contracts; do not introduce them for ordinary setup/teardown or infer their
behavior from these two hooks. If runtime evidence contradicts this reference,
report the specific mismatch and check the deployed runner version.
