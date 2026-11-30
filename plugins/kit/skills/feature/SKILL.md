---
name: feature
description: Build one feature, or one slice of a bigger one, on a feat/<kebab-name> branch in a project built on the nestjs-react-monorepo-starter template - checks a clean tree on an up-to-date main, writes a brief and waits for the user to confirm it, creates the branch and a docs/features/<kebab-name>.md feature file from template.md, plans the phases (shared, database, api, web) with their test cases and stops at the plan gate, stops again at the migration SQL gate, then builds each phase tests first with one commit per reason (usually one per phase), runs the kit:verify gate and marks the feature file done. Resumes from the first unchecked item in the feature file. Sends bug-shaped work to /kit:fix. Never pushes, never merges and never opens a PR. Run it as /kit:feature.
disable-model-invocation: true
allowed-tools: Bash(git branch --show-current), Bash(git status *), Bash(git fetch origin), Bash(git rev-list *), Bash(git log *), PowerShell(git branch --show-current), PowerShell(git status *), PowerShell(git fetch origin), PowerShell(git rev-list *), PowerShell(git log *)
---

# Feature

One feature, or one slice of one, planned and built in phases on its own
branch. The user runs it as `/kit:feature`, with the feature described in
the same message or the next.

Running `/kit:feature` and confirming the brief in step 1 is the user
telling you to make the feature file commit in step 2. Approving the plan
in step 3 is the user telling you to make every commit of the phases on
this branch, and approving the migration SQL in step 4 covers the database
commit, as `kit:git-conventions` rule 14 requires. No extra stop per
commit. It covers commits on this branch only: no push, no merge, no PR.

This skill orders the work. It does not cover:

- Which tests, at which level, and how they are named. That is
  `kit:testing-standards`.
- How the code is shaped. That is `kit:backend-architecture-nestjs`,
  `kit:api-conventions` and `kit:frontend-architecture`.
- Branch names and commit messages. That is `kit:git-conventions`.
- The gate. That is `kit:verify`.
- Shipping the branch. That is `kit:pr`, which the user runs.

Each step loads only the skills it names. This skill does not repeat their
rules.

## How to use this skill

0. Check the preconditions, or resume.
1. Write the brief. Stop for the user's reply.
2. Create the branch and the feature file.
3. Plan. Hard gate: stop for the user's approval.
4. Database phase. Hard gate: stop for the user's approval.
5. Build the other phases.
6. Finish.

Run the steps in order. At a stop, end the turn and wait. At a failure,
stop and report it with the output that shows it.

## Output style and scope

No em dashes anywhere you write: the brief, the feature file, test names,
commit messages, and the report. Use a hyphen, a comma, or rewrite the
sentence.

Build the planned feature and stop. Anything out of scope you find on the
way goes in the feature file's "Later" section, not in the branch.

## Rules

**1. Commands work in PowerShell and in bash.**
Run every command from the repo root, one per call. No `&&`, no `||`, no
pipe, no `VAR=value cmd`, no `2>/dev/null`.

**2. The base is `origin/main`.**
Use the project's base branch name wherever this skill says `main` when it
is not `main`.

**3. The feature file is the source of truth.**
`docs/features/<kebab-name>.md`, created from [template.md](template.md),
committed on the branch. `<kebab-name>` is the branch name without `feat/`:
`kit:pr` finds the file by that name. Progress lives in its checkboxes and
its `status`. Resuming means opening it and going on from the first
unchecked item. Never redo a checked item.

**4. Hard gates.**
Two gates: the plan with its test cases (step 3) and the migration SQL
(step 4). At a gate, set `status: "awaiting approval: <gate>"` in the
feature file, quoted so the frontmatter stays valid YAML, show what is to
be approved, then stop and end the turn.
Approval comes only from the user, in a later turn, after the gate was
shown. Never approve a gate yourself, never go on in the same turn, and
never read an earlier message as approval for a gate not yet shown. A
plan change (step 5) is a gate too: `"awaiting approval: plan update"`.

At a gate the tree holds the gate's uncommitted files. The commit comes
after approval.

**5. Three tries.**
After 3 approaches that did not solve the same problem, stop. Report each
approach and why it failed.

## Steps

**0. Check the preconditions, or resume.**

```
git status --short
git branch --show-current
```

- `main`: the tree must be clean and `main` level with `origin/main`. Run
  the checks in `/kit:fix` step 1 (`git fetch origin`,
  `git rev-list --count main..origin/main`,
  `git rev-list --count origin/main..main`), with its messages reading
  `Cannot start a feature`. Then go to step 1.
- `feat/<kebab-name>` with `docs/features/<kebab-name>.md`: resume. Read
  the feature file.
  - `status: "awaiting approval: <gate>"`: the only dirty files may be the
    gate's files. Show the gate again and stop. This run is not approval.
  - Otherwise, with a dirty tree (a stop mid-phase, a 3-tries stop):
    show `git status --short` and the feature file's first unchecked
    item, then ask
    `Keep these changes and continue, or discard them?` and stop. Never
    discard without the user's answer.
  - Otherwise, with a clean tree: read
    `git log --oneline origin/main..HEAD`, then go on from the first
    unchecked item.
- `feat/<kebab-name>` with no feature file: ask
  `On <branch> with no feature file. Start one here, or switch to main?`
  and stop.
- Anything else, or empty output (a detached HEAD): stop with
  `Cannot start a feature: on <branch>, not main. Switch to main first.`

Database check. When the feature likely touches the database (the
request says so, or the brief has `DB change: likely`), run it before any
edit: here when resuming, after the brief is confirmed when starting.

1. `docker compose ps`: the `postgres` service must be running, or
   healthy.
2. `prisma migrate status`, through the template's migration procedure
   (`CLAUDE.md` and the `prisma-cli` skill).

Postgres down, drift, or a pending or failed migration: stop and report
the output. Never reset the database, `prisma migrate reset` included,
without the user's explicit consent.

**1. Write the brief.**

Ask only the questions whose answers change the scope. Then write:

```
Goal:         one line
Behaviour:    what the user sees
In scope:     the list
Out of scope: the list
Apps:         api, web, shared
DB change:    likely or no
```

Size check:

- Bug-shaped (wrong behaviour, a small fix): stop with
  `This is a bug. Run /kit:fix.`
- Too big for one PR: propose slices, each its own feature file, branch
  and PR, merged in order (`kit:git-conventions` rule 10). This run builds
  one slice. The others go in its "Later" section.

Stop with `Confirm the brief, or correct it.` Wait for the user's reply.
Never go on in the same turn. After confirmation, with `DB change: likely`,
run the step 0 database check before step 2.

**2. Create the branch and the feature file.**

Load `kit:git-conventions`. The branch follows its rule 8,
`feat/<kebab-name>`.

```
git switch -c feat/<kebab-name>
```

Create `docs/features/<kebab-name>.md` from [template.md](template.md):
frontmatter filled in, `status: planning`, the brief in "Brief" and "Out
of scope". Stage it by path and commit it as the first commit,
`docs: <subject>`, no scope (rule 2).

**3. Plan.**

Load `kit:testing-standards` and, for the apps in the brief:

| The plan touches                                         | Load                              |
| -------------------------------------------------------- | --------------------------------- |
| `apps/api`, `prisma/`                                    | `kit:backend-architecture-nestjs` |
| an endpoint, a request or response schema, a status code | `kit:api-conventions`             |
| `packages/shared`                                        | `kit:api-conventions`             |
| `apps/web`                                               | `kit:frontend-architecture`       |

Read the code the feature touches, read-only. Write the plan into the
feature file's "Plan":

- Phases in order, skipping any that do not apply: shared (Zod schemas,
  types, error codes), database, api, web.
- Per phase: the files to add or change, and a checkbox list.
- Per phase: the test cases, each a name and what it asserts, at the level
  and with the cases `kit:testing-standards` asks for.
- Risks and open questions.

Set `status: "awaiting approval: plan"`. Show the plan. Hard gate (rule 4):
stop with `Approve the plan, or correct it.`

After approval: set `status: in progress`, add a dated line to
"Decisions", and commit the feature file, `docs: <subject>`.

**4. Database phase.**

Only when the plan has one. Load `kit:backend-architecture-nestjs`. Edit
the right `prisma/models/<domain>.prisma`. Create the migration through
the template's migration procedure, create-only, so nothing is applied
(`prisma migrate dev --create-only`).

Show the SQL. Name anything destructive: a drop, a rename, a `NOT NULL`
added to an existing table, a type change. Fill in the feature file's
"Migration". Set `status: "awaiting approval: migration SQL"`. Hard gate
(rule 4): stop with `Approve the migration SQL, or correct it.`

After approval: apply the migration, regenerate the Prisma client, tick
the box, set `status: in progress`, then commit as in step 5.

**5. Build the other phases.**

For each remaining phase, in plan order:

1. Load only that phase's skills, from the table in step 3.
2. Write the phase's planned tests, then the code.
3. Run that package's tests. All must pass.
4. Run `kit:verify` with the Skill tool and follow it to the end, as
   `kit:git-conventions` rule 6 requires. When its report has a `fail` or
   a `Not verified:` line, fix and run it again, within rule 5. When it
   still fails, stop with the report. Do not commit until it passes.
   A `Not verified:` line for something outside the code (the DB is down,
   a service is not running) stops at once. Report it and say what the
   user needs to do, e.g. start Postgres, then rerun `/kit:feature` to
   resume.
5. Only after it passes, tick the phase's boxes in the feature file.
6. Load `kit:git-conventions`. One commit per reason for change (its
   rule 5), usually one per phase, `<type>(<scope>): <subject>`, scope by
   its rule 2. Stage its files and the feature file by path. The boxes go
   in the same commit as the work they tick, never a commit of their own.

The approved tests are locked. Do not edit, loosen or skip one. If one now
looks wrong, stop and ask.

When the plan turns out wrong (a new file area, a new endpoint, a schema
change it does not have), stop. Explain what changed, write the proposed
update into the plan, and gate it (rule 4).

Anything out of scope goes in "Later", one line each. Do not build it.

**6. Finish.**

Run `kit:verify` with the Skill tool and follow it to the end. When it
fails, fix and run it again, within rule 5. When it still fails, stop and
report.

A `Not verified:` line for something outside the code (the DB is down, a
service is not running) stops at once. Report it and say what the user
needs to do, e.g. start Postgres, then rerun `/kit:feature` to resume.

Only after it passes: a fix verify made to code goes in its own commit,
type and scope by `kit:git-conventions`. Then tick the last box, set
`status: done`, and commit the feature file, `docs: <subject>`.

`done` means built and verified on the branch. Whether it shipped is git's
answer: the feature file on `main` means merged.

Report:

```
Branch:    feat/<kebab-name>
Feature:   docs/features/<kebab-name>.md
Slice:     <n> of <total>, or none
Commits:   every commit since origin/main, <hash> <subject>
Later:     the "Later" items, or none
Run /kit:pr
```

The last line is exactly `Run /kit:pr`. Do not run it yourself.

## Hard rules

- Three stops need the user's reply: the brief (step 1), the plan
  (step 3) and the migration SQL (step 4), plus any plan update. Never
  approve one yourself, and never go on in the same turn.
- One feature file per feature, the source of truth. Never redo a checked
  item.
- Never push. Never merge. Never run `/kit:pr` or open a PR.
- Never force push, never commit on `main`, never touch `main`.
- Never reset the database without the user's explicit consent.
