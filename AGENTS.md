# ROCm Workspace Hub

Central dispatch workspace for ROCm development projects. This repo owns project/worktree discovery and local workspace conventions.

## Source of Truth

- Repository projects → immediate git directories under `repos/<project>/`, gitignored.
- Workspace-local worktrees → `worktrees/<project>/<branch-suffix>/`, gitignored.
- Worktree branches must use the `users/sareeder/` prefix; the directory uses only the suffix (`users/sareeder/feature-x` → `feature-x`).
- Bootstrap and clone setup → `docs/repo-setup.md`
- GPU access (local GPUs and the Alola cluster) → `docs/gpu-access.md`
- Commands → `.claude/commands/*.md`
- Agents → `.shared/agents/*.md` (symlinked into `.claude/agents/` and `.codex/agents/`)
- Skills → `.shared/skills/*/` (symlinked into `.claude/skills/` and `.codex/skills/`)
- Teams agent (bot) → `repos/mlse-tools-internal/teams-bot/`

Repository names and worktrees are discovered from the filesystem; do not add project metadata files.

## Default Agent Execution

- Stay local to the controller host/container for orchestration, editing, git, GitHub, and Teams replies.
- Use this workspace for source checkout discovery and local file operations.

## hipDNN Review

- Use `reviews/hipdnn-knowledge/` under this workspace root as the durable `hipdnn-deep-review` knowledge directory. Resolve it to an absolute path. An explicit `knowledge:<dir>` takes precedence.
- If `gh skill` is unavailable, refresh the `rocm-pr-quality` base from `ROCm/TheRock` `main` through the local `repos/therock/` clone. Read the skill from the fetched commit. Use the installed base if the fetch fails.
- Store packaged PR records and shared hipDNN articles in `repos/rocm-hipdnn-knowledge/` (`git@github-amdeng:AMD-ROCm-Internal/rocm-hipdnn-knowledge.git`).
- Summarize `hipdnn-deep-review` outcomes in the PR description (`## Testing Summary` and `## Testing Checklist`). Do not link internal `AMD-ROCm-Internal/rocm-hipdnn-knowledge` URLs or local `$EVIDENCE` paths in public `ROCm/*` PR descriptions. Share packaged PR records internally (Teams or Jira).

## GPU Access

Use `docs/gpu-access.md` for the full procedure. Summary:

- **Local:** this host has three MI210 GPUs (gfx90a). Run gfx90a builds and tests here.
- **Alola:** use the cluster for other architectures (gfx950, gfx942, gfx1151 and others). Run `ssh alola` from this host. The key and the aliases are in `~/.ssh`. Never print or commit the key.
- On Alola, run GPU work on a compute node, never on a login node. Use `srun -p miopen -A miopen --constraint=GFX950 --gres=gpu:1` (replace the architecture as necessary) inside `tmux` on the login node. Clone the code into node-local `/tmp`, because `AUSTIN` nodes do not share the login-node home.
- **Alola container images:** `/cluster/images/hipdnn/` holds the hipDNN development images as enroot squashfs files. Use them with pyxis: `srun ... --container-image=/cluster/images/hipdnn/hipdnn_latest_<arch>.sqsh --container-mounts=/cluster:/cluster`.
  - Names: `hipdnn_<YYYYMMDD>_<arch>[_asan].sqsh` for `gfx90a`, `gfx942`, `gfx950`. `hipdnn_latest_<arch>[_asan].sqsh` are symlinks to the newest build. The folder keeps about three weeks of builds.
  - Contents (gfx942 image, 2026-10-17 build): Ubuntu 24.04, TheRock ROCm 10.2.0 in `/opt/rocm`, `hipcc`, `cmake`, `ninja`, `git`, Python 3.12. No PyTorch and no Python ML packages. Install them in a venv in node-local `/tmp`, or in the home directory on `MARKHAM` nodes (they share the login-node home).
  - Inside the container the home directory is read-only unless you mount it: add `$HOME:$HOME` to `--container-mounts`. Set `PIP_CACHE_DIR=/tmp/pipcache`.
  - Builds: a `scrontab` job of user `sareeder` runs every Saturday at 02:00. It runs `/cluster/tools/mlse-tools-internal/alola/libraries/hipdnn/create_full_docker_build.slurm` with the `projects/hipdnn/dockerfiles/Dockerfile.ubuntu24` file from `rocm-libraries` `develop`. Logs are in `/cluster/logs/scron/hipdnn-weekly-<arch>[-asan]-<jobid>.out`.
  - Other files in the folder (`cerb-*`, `ckdsl-*`, `hipdnn_20260528_cerb.sqsh`) belong to other users. Do not delete them.
- In the Teams `agent-runner` container, `~/.ssh` has no Alola key. Use `alola-session` there.

## Workflow Principles

1. Plan first for non-trivial tasks.
2. Use subagents liberally for independent implementation/review work.
3. Verify before done with a build, test, or focused review.
4. Attempt autonomous bug fixing before escalating.

### Design and Escalation

- Use `docs/design-and-escalation.md` as the full policy record.
- Triage work before planning. Use GREEN for established, locally verifiable changes. Use Design mode for open decisions.
- Do not draft a plan while an architectural decision remains open.
- Workers must return `STOP: <violated invariant>` with evidence and one alternative. They must not work around the issue.
- Stop all affected implementation dispatches after a `STOP:` result or contradicted assumption.
- Escalate decisions with structured options. Resume with a fresh agent after sign-off.
- Treat a documented halt with evidence as a successful dispatch result.

### Open-Ended Work

Principle 1 covers tasks that have a groove. When there isn't one — a new subsystem, a new representation or protocol, an ownership boundary between components, or a rewrite — the codebase does not supply the missing decisions, and an agent asked to implement settles them silently while writing code. The review then lands on a coherent implementation of a design nobody chose.

For that work, read the `design-first` skill and keep the modes separate: orient → investigate → debate → decide → plan → implement → verify → checkpoint. Recommendations, not gates; the point is that implementation stays behind the last decision actually validated.

- State the mode before shifting: "gather context and concur or challenge", "do not turn this into a task yet", "implement this milestone and stop".
- Separate required properties from candidate mechanisms, so a pivot reads as progress rather than failure.
- Do not plan while the design is open. A plan containing "choose an appropriate representation" still hides design work inside implementation.
- Bound each milestone: exact outcome, out-of-scope list, acceptance evidence, and the event that stops the agent.
- Build a local correctness oracle before end-to-end runs — fixtures, dumps, invariant checks. `X violates invariant Y` beats "the run looked wrong".
- Stop a bad path by naming the violated invariant, not by restating the request more forcefully.
- Record fixed point, decisions, rejected alternatives, invariants, and open questions in the project's design docs. It is the part that survives a pivot.

Spikes are expected to be thrown away: one narrow question, a hard stop, hard-coded values allowed only while the spike stays disposable. Keep the evidence, discard the structure.

### Review Comments on Your PRs

Address review comments without a confirmation step for each comment. Do not add replies that only say "Done".

1. Read every open thread. Check each claim against the code before you act. Treat a false positive as non-trivial.
2. Fix the valid comments. Verify the fixes, then push.
3. Resolve each trivial thread without a reply. A thread is trivial when the commit fully does what the comment asks: wording, docs, PR description, or a small code fix.
4. Draft a reply for each non-trivial thread: a disagreement, a false positive, a fix that differs from the request, a partial fix, a design change, or a question that needs an answer. Keep it short: what changed, the evidence, and any remaining gap.
5. Show the drafts to the user. Post a reply only after the user approves it, then resolve that thread.
6. Report which threads you resolved and which drafts wait for approval.

Resolve threads with the GraphQL `resolveReviewThread` mutation. Get the thread IDs from `pullRequest.reviewThreads`. Put summary changes in the PR description, not in a top-level comment.

## Jira Ticket Tracking

Automatically manage Jira ticket lanes for each PR and keep every ticket in step with its PR. Do this proactively without a confirmation step or a prompt from the user. Find the ticket key in the PR title, the PR body, or the branch name (for example `ALMIOPEN-1234`). If a PR has no ticket key, do not guess one. Ask the user.

| PR event | Ticket status |
|---|---|
| Work starts on the branch | Implementation |
| PR opens as draft | Implementation |
| PR is marked ready for review | Review (`Ready for Code Review`) |
| Reviewer requests changes, or the PR returns to draft | Implementation (`Rework Implementation`) |
| PR is merged | Done (`Resolved`) |
| PR is closed without a merge | Leave the status. Tell the user. Do not resolve the ticket. |
| Work cannot continue | Blocked. Add a comment with the reason. |

Rules:

1. Run `jira_get_transitions` before each move. Transition IDs depend on the current status. Use the transition name, not a remembered ID.
2. The workflow moves one step at a time. For example, Open goes to Implementation before Review. Do each step in order.
3. `Resolved` requires a comment. Write one line with the PR link, for example `Merged: ROCm/rocm-libraries#13763.`
4. Check the status again after each move. Do not move a ticket that is already at or past the target status.
5. Do not resolve a ticket from a draft or open PR. Use the merge as the only completion evidence. A ticket that has several PRs stays in Review until every PR is merged or closed.
6. Check ticket statuses at the end of each PR session. This includes after a push, a ready-for-review change, and a merge. Report each change in the summary.
7. Handle Jira lane transitions automatically whenever you start branch work, open or update a PR, mark a PR ready for review, address requested changes, or merge a PR. If Jira tools are unavailable in the current session, state the required lane change in the summary.

## Key Rules

1. Use absolute paths when operating inside project clones/worktrees.
2. Each worktree keeps its own `build/` and `.venv`.

## ASD-STE100 Writing Standard

All agents SHOULD generally use ASD-STE100 Simplified Technical English for all communication, including comments, plans, task descriptions, summaries, reports, and other prose.

- Use short, direct sentences. Use one main action in each sentence.
- Use the active voice. Name the actor when the actor is not clear.
- Use the imperative mood for instructions. Start each instruction with a verb.
- Use the present tense for facts. Use the future tense only for planned results.
- Use common, approved words and one term for each concept. Define each abbreviation at first use.
- Use specific terms. Do not use vague words, idioms, slang, metaphors, or unnecessary qualifiers.
- Avoid nominalizations, noun strings, and hidden verbs. Use a direct verb for each action.
- Do not use `and/or`, `etc.`, or ambiguous pronouns.
- Keep each sentence to 25 words or fewer when practical.
- Use numbered steps for procedures. State a condition before the action when the condition controls the action.
- State the action, reason, or result in each comment and plan. Do not add filler text.
- Keep command names, paths, identifiers, and required syntax unchanged.
