---
name: <kebab-name>
status: planning
# planning | "awaiting approval: <gate>" | in progress | done
branch: feat/<kebab-name>
slice: none
# none, or "<n> of <total>"
created: <YYYY-MM-DD>
---

# <Feature title>

## Brief

- Goal: <one line>
- Behaviour: <what the user sees>
- In scope: <list>
- Apps: <api, web, shared>
- DB change: <likely | no>

## Out of scope

- <one line per item>

## Plan

### <Phase: shared | database | api | web>

Files: <paths to add or change>

- [ ] <step>

Tests:

- [ ] <spec file>: <test name> - <what it asserts>

### Risks and open questions

- <one line per item>

### Finish

- [ ] kit:verify passes, status done

## Migration

- SQL: <tables and columns added, changed or dropped>
- Destructive: <none, or what>
- Approved: <YYYY-MM-DD>

## Decisions

- <YYYY-MM-DD>: <decision and why, one line>

## Later

- <found on the way, not built here>
