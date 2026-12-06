---
name: apply-recipe
description: Apply one kit recipe (an optional feature such as uploads, payments, email or jobs, written once under the kit's recipes folder) to a project built on the nestjs-react-monorepo-starter template, on a feat/<recipe-name> branch - stops when the kit has no recipes, lists the recipes and which are applied when no name is given, checks a clean tree on an up-to-date main, that the recipe exists, is not applied and every recipe it requires is, plans the files, schema changes, env vars and commits from the recipe and the project into a docs/features/<recipe-name>.md feature file and stops at the plan gate, stops again at the migration SQL gate when the recipe changes the schema, then applies the steps one commit each, adapting the reference code to the project, runs the kit:verify gate before every commit and records the recipe under "## Applied recipes" in CLAUDE.md. Never upgrades or removes a recipe, never pushes, never merges and never opens a PR. Run it as /kit:apply-recipe <name>.
disable-model-invocation: true
argument-hint: '[recipe-name]'
arguments: [recipe]
allowed-tools: Bash(git branch --show-current), Bash(git status *), Bash(git fetch origin), Bash(git rev-list *), Bash(git log *), PowerShell(git branch --show-current), PowerShell(git status *), PowerShell(git fetch origin), PowerShell(git rev-list *), PowerShell(git log *)
---

# Apply recipe

One recipe, applied on its own branch, one commit per recipe step. The user
runs it as `/kit:apply-recipe <name>`, or `/kit:apply-recipe` to list the
recipes. This run's name is `$recipe`, empty when none was given.

A recipe is a folder in the kit: `${CLAUDE_PLUGIN_ROOT}/recipes/<name>/`,
holding `RECIPE.md` and a `reference/` folder of working code from the
project the recipe came from. [template.md](template.md) is the format.
Read recipe files with the Read and Glob tools at that path, never with
the shell: the path is filled in here, not set in the shell's environment.
The other kit skills this one points to are at
`${CLAUDE_PLUGIN_ROOT}/skills/<skill>/SKILL.md`, and the feature template
at `${CLAUDE_PLUGIN_ROOT}/skills/feature/template.md`. Read them there
when a step sends you to them.

Running `/kit:apply-recipe <name>` and approving the plan in step 3 is the
user telling you to make the feature file commit and every step commit on
this branch. Approving the migration SQL in step 4 covers the step that
holds the migration, as `kit:git-conventions` rule 14 requires. No extra
stop per commit. It covers commits on this branch only: no push, no merge,
no PR.

This skill applies a recipe. It does not cover:

- Which tests, at which level, and how they are named. That is
  `kit:testing-standards`.
- How the code is shaped. That is `kit:backend-architecture-nestjs`,
  `kit:api-conventions` and `kit:frontend-architecture`.
- Branch names and commit messages. That is `kit:git-conventions`.
- The gate. That is `kit:verify`.
- The feature file and the gates. That is `kit:feature`, whose template
  and gate rules this skill reuses.
- Shipping the branch. That is `kit:pr`, which the user runs.
- Upgrading or removing an applied recipe. Nothing does that yet.

Each step loads only the skills it names. This skill does not repeat their
rules.

## How to use this skill

0. Check that the kit has recipes. With no name, list them.
1. Check the preconditions, or resume.
2. Plan.
3. Plan gate. Hard gate: stop for the user's approval.
4. Apply the steps, with the migration SQL gate when there is one.
5. Finish.

Run the steps in order. At a stop, end the turn and wait. At a failure,
stop and report it with the output that shows it.

## Output style and scope

No em dashes anywhere you write: the plan, the feature file, test names,
commit messages, and the report. Use a hyphen, a comma, or rewrite the
sentence.

Apply the recipe as written and stop. Anything else you find on the way
goes in the feature file's "Later" section, not in the branch.

The reference code is an example, not a patch. Names, paths, imports, the
package scope and the module wiring follow the target project and the kit
skills. Never paste a reference file blind.

## Rules

**1. Commands work in PowerShell and in bash.**
Run every command from the repo root, one per call. No `&&`, no `||`, no
pipe, no `VAR=value cmd`, no `2>/dev/null`.

**2. The base is `origin/main`.**
Use the project's base branch name wherever this skill says `main` when it
is not `main`.

**3. The feature file is the source of truth.**
`docs/features/<name>.md`, made from `kit:feature`'s
[template.md](../feature/template.md), with the rules of `kit:feature`
rule 3. Its "Brief" holds the line `- Recipe: <name> v<version>`. Its
"Plan" has one `### Step <n>: <title>` section per recipe step, in recipe
order, in place of the template's phases.

**4. Hard gates.**
Two gates: the plan (step 3) and the migration SQL (step 4), plus any plan
update. They work as in `kit:feature` rule 4: the status in the feature
file, quoted, the gate shown, then stop. Approval comes only from the user,
in a later turn.

**5. Three tries.**
After 3 approaches that did not solve the same problem, stop. Report each
approach and why it failed.

**6. Applied means recorded in `CLAUDE.md`.**
A recipe is applied when the project's `CLAUDE.md` has a line
`- <name> v<version>` under `## Applied recipes`. No `CLAUDE.md`, no
heading, or no line means not applied.

## Steps

**0. Check that the kit has recipes. With no name, list them.**

Glob `*/RECIPE.md` in `${CLAUDE_PLUGIN_ROOT}/recipes`. No folder, or no
match, means the kit has no recipes: stop with
`No recipes yet.` Do this before anything else, with or without a name.

With no name (`$recipe` is empty): read each `RECIPE.md` frontmatter and the
project's `CLAUDE.md`, then print one line per recipe, by name:

```
<name>  v<version>  <summary>  applied: v<n>, or no
```

Then stop. Do not start a recipe.

**1. Check the preconditions, or resume.**

```
git status --short
git branch --show-current
```

- `main`: the tree must be clean and `main` level with `origin/main`. Run
  the checks in `/kit:fix` step 1 (`git fetch origin`,
  `git rev-list --count main..origin/main`,
  `git rev-list --count origin/main..main`), with its messages reading
  `Cannot apply <name>`. Then the recipe checks below.
- `feat/<name>` with `docs/features/<name>.md` whose Brief has
  `- Recipe: <name> v<version>`: resume, as in `kit:feature` step 0.
- Anything else, or empty output (a detached HEAD): stop with
  `Cannot apply <name>: on <branch>, not main. Switch to main first.`

The recipe checks, on `main`, in order. Stop at the first that fails.

1. `<name>` is a folder under `${CLAUDE_PLUGIN_ROOT}/recipes` with a
   `RECIPE.md`. Otherwise stop with `No recipe named <name>.` and the list
   from step 0.
2. Not applied (rule 6). The same version: stop with
   `<name> v<version> is already applied.` Any other version: stop with
   `<name> v<n> is applied and this kit has v<version>. Upgrades are out of scope.`
3. Every name in `requires` is applied. Otherwise stop with
   `<name> requires <missing>. Apply it first: /kit:apply-recipe <missing>.`
4. When the recipe has `reference/api/`, it has the folder for this
   project's backend: `reference/api/nestjs/` when `apps/api/package.json`
   depends on `@nestjs/core`. Otherwise stop with
   `<name> has no reference for this project's backend.`

Database check. When the recipe's "Schema changes" is not `None`, run the
`kit:feature` step 0 database check before any edit. Never reset the
database without the user's explicit consent.

**2. Plan.**

Read `RECIPE.md` and every file under its `reference/`. Load
`kit:testing-standards` and the skills in `kit:feature` step 3's table for
the apps the recipe touches. Read the project code the recipe touches,
read-only: where each reference file lands, what it imports, the module it
wires into.

Load `kit:git-conventions`. The branch follows its rule 8:

```
git switch -c feat/<name>
```

Create `docs/features/<name>.md` from the feature template: frontmatter
filled in, the Brief from "What it adds" with the `- Recipe:` line, and the
recipe's out of scope items. Write the plan into "Plan", one section per
recipe step:

- The commit message, from the recipe, with the scope checked against the
  files this project's step really changes.
- The files to add or change in this project, each with the reference file
  it adapts, and a checkbox list.
- The env vars the step adds, with where each is validated.
- The test cases from the recipe's "Tests" for this step, adapted, at the
  level and with the cases `kit:testing-standards` asks for.

Then, after the steps:

- Schema changes, from the recipe, against this project's models.
- The `CLAUDE.md` lines, and the `- <name> v<version>` line, in the last
  step.
- Risks and open questions: every place where the project differs from the
  reference and the adaptation is a judgment call.

**3. Plan gate.**

Set `status: "awaiting approval: plan"`. Format the feature file with
`pnpm exec prettier --write docs/features/<name>.md`, and read it back:
Prettier rewraps long lines, so keep each code span short enough to stay
on one line. Leave the feature file uncommitted. Show the plan. Hard gate
(rule 4): stop with `Approve the plan, or correct it.`

After approval: set `status: in progress` and add a dated line to
"Decisions". Run `kit:verify` with the Skill tool and follow it to the
end, as `kit:git-conventions` rule 6 requires for every commit. Then stage
the feature file by path and commit it, `docs: plan the <name> recipe`.

**4. Apply the steps.**

For each recipe step, in order:

1. Load only that step's skills, from the table in `kit:feature` step 3.
2. When the step holds the schema change, first make it as in
   `kit:feature` step 4: the model, then the migration create-only. Show
   the SQL, name anything destructive, fill in "Migration", set
   `status: "awaiting approval: migration SQL"`, and stop with
   `Approve the migration SQL, or correct it.` After approval: apply it,
   regenerate the Prisma client, set `status: in progress`, then go on with
   the step.
3. Write the step's planned tests, then the code, adapting the reference
   files the plan names.
4. Run that package's tests, then `kit:verify` with the Skill tool, and
   commit, as in `kit:feature` step 5, items 3 to 6. The commit message is
   the one in the plan. The step's boxes go in its commit.

The approved tests are locked, as in `kit:feature`. When the plan turns out
wrong, gate a plan update as `kit:feature` step 5 does.

The last step also adds the recipe's "CLAUDE.md lines" to the project
`CLAUDE.md`, and the line `- <name> v<version>` under `## Applied recipes`,
a heading added at the end of the file when it is missing. Tick the last
box and set `status: done` in the same commit.

**5. Finish.**

Run `kit:verify` with the Skill tool once more on the whole branch and
follow it to the end, as in `kit:feature` step 6. A fix it made goes in its
own commit.

Report:

```
Branch:    feat/<name>
Recipe:    <name> v<version>
Feature:   docs/features/<name>.md
Commits:   every commit since origin/main, <hash> <subject>
Later:     the "Later" items, or none
Run /kit:pr
```

The last line is exactly `Run /kit:pr`. Do not run it yourself.

## Hard rules

- Two stops need the user's reply: the plan (step 3) and the migration SQL
  (step 4), plus any plan update. Never approve one yourself, and never go
  on in the same turn.
- Never upgrade, remove or re-apply a recipe.
- Never paste reference code without adapting it to the project.
- Never push. Never merge. Never run `/kit:pr` or open a PR.
- Never force push, never commit on `main`, never touch `main`.
- Never reset the database without the user's explicit consent.
