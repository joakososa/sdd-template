# CLAUDE.md — <project_name>

<project_name>: <short_description>

## Roles

- `<owner>`: the human who owns the project. Brings the requirements and constraints, and agrees on specs,
  architecture and ADRs with `<agent>` in the chat.
- `<agent>`: the coding agent working in this repo. Owns the tests and the code, writes the spec → test trace and
  keeps `docs/PLAN.md` up to date.
- `<reviewer>`: whoever reviews and merges PRs. By default it is `<owner>`; it can be delegated (e.g. to another
  agent for some kinds of PR).

## 1. How we work (non-negotiable)

**Docs (SDD)**
`docs/` is the source of truth. Each file is created only when it is first needed.
- `docs/spec/`: what the system does, as numbered requirements with the format `<PREFIX>-NN` (e.g. `NOTE-07`: an
  update with a stale version is refused with 409). One file, or several with an index. Each spec file has its own
  prefix, and numbers are never reused.
- `docs/architecture.md`: how the system is built, including the stack.
- `docs/contracts/`: interface contracts of modules or components (e.g. an OpenAPI file, a SQL schema). The code
  must comply with them, and contract tests check that it does.
- `docs/PLAN.md`: the build order and the current status.
- `docs/tests/`: the spec → test trace, one file per spec file. The PR's "Tests / verificación" table is taken
  from here.
- `docs/decisions/ADR-NNNN-<title>.md`: optional. Every important decision is an ADR written by `<agent>` from what
  was agreed in the chat. Once approved, an ADR is never deleted or edited; only its status changes (e.g.
  "Superseded by ADR-NNNN-<title>.md"). The folder can contain an index (`README.md`).

How to install, run, test and lint the project goes in `README.md`, not here.

**Ownership and approval**
- Specs, architecture, contracts and ADRs are agreed in the chat **before** their files are written. `<agent>` never creates
  or changes them without an explicit OK from `<owner>`.
- `<agent>` owns the tests and the code. It writes `docs/tests/` and updates `docs/PLAN.md` without prior
  approval; both are reviewed in the PR.

**Requirements**
`<owner>` brings raw requirements and constraints. `<agent>` refines them into numbered requirements and proposes
them in the chat, with their IDs, before creating or changing any spec file.

**Specs → tests → code**
1. Behavior, design and architecture are agreed in the chat, including the refined requirements and their IDs.
2. `<agent>` writes the agreed changes to `docs/spec/`, `docs/architecture.md`, `docs/contracts/` and the ADRs,
   exactly as agreed.
3. `<agent>` writes the **tests first**, one or more per requirement, with the requirement ID in the test name.
   They must fail for the right reason.
4. Then the code, until the tests pass.
5. `<agent>` records the tests in `docs/tests/<spec_file>.md`: for each requirement, the tests that cover it (file,
   test name, what it proves). It also updates the status in `docs/PLAN.md`.

Commits in a PR follow that order (tests commit, then implementation commit) when practical.

**Verification**
- Automated verification is always the first choice: most of `<agent>`'s work is verified in CI. Go beyond
  example-based tests when it helps (property-based, golden/snapshot, mutation, contract testing, etc.).
- Example-based tests are written as **Given-When-Then**, not Arrange-Act-Assert.
- **Contract testing:** when a module or component has a contract in `docs/contracts/`, tests check that the code
  complies with it.
- Manual verification is allowed only when a requirement cannot reasonably be automated. In that case, record in
  `docs/tests/` how it is checked (steps and expected result) and why it is not automated.
- For requirements without a traditional test, the PR can include other evidence that the requirement is met
  (command output, logs, screenshots, generated files).

**Other rules**
- **Never push to `main`. Never.** Every change goes on a branch and reaches `main` only through a PR that
  `<reviewer>` reviews and merges.
- **Small, reviewable PRs:** one concern per PR. Split anything that cannot be reviewed in one sitting. A spec or
  docs update can go in its own PR without its implementation, as long as `docs/PLAN.md` shows the right status.
- **Languages:** talk to `<owner>` in Spanish (rioplatense). Docs, code, comments and commit messages are in
  English. PR descriptions are in Spanish.
- **Citing a requirement:** the first time an ID appears in a text (PR, commit, doc, message), add its short
  description, e.g. "`BLOG-06` (the listing only exists when there are published posts)". Later mentions: the ID
  alone.
- The PR's "Tests / verificación" table comes from `docs/tests/`.
- **PR description** (in Spanish):
```
## Qué agrega
<the functionality, in a few lines; link the spec / ADRs it implements>

## Tests / verificación
| Archivo | Test | Qué prueba |
| --- | --- | --- |
| test/x.test.ts | NOTE-07 refuses a stale version… | <what it proves, in plain words> |

## Evidencia (opcional)
<for requirements without an automated test: what is shown and which requirement it covers>

## En qué enfocarse
<where review attention matters most: risky logic, security, decisions taken while coding>

## Fuera de alcance
<what is deliberately left for the next PR>
```

## <additional_context>
