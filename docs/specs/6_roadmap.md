# Shall-Driven Development: roadmap

The milestones and the order of the planned features, the decision gates, and the settled
decisions that no other document records. Their form and states: `standard/process.md`, sections
4.2 to 4.4.

**IDs:** numbers missing from a table are retired and not reused.

---

## 1 Milestones

| Milestone | Name | Goal |
| --------- | ---- | ---- |
| M0 | Version 1.0.0 | A standard that has proved itself: its text, the trace tool that checks it and the CI workflow that runs the tool, tried on this repository and on a real project. |
| M1 | Dependencies between projects | A project states what it needs from another one, and the statement is checked. |
| M2 | Project template | A project is created from a template and kept current with it. |

**Exit criterion of every milestone:** `standard/process.md`, section 4.2.

---

## 2 Planned features

| # | Milestone | Feature | Kind | State | Scope | Requirements | Depends on |
| - | --------- | ------- | ---- | ----- | ----- | ------------ | ---------- |
| 1 | M0 | `trace-tool` | new (TRACE) | Planned | The program that reads a project's documents and tests, writes `7_traceability.md` and reports the errors of `standard/process.md`, section 7.3; the statuses it derives; readers for the test markers, the first for pytest, a test framework for Python (DEC-4); how an ID of another project is told from the project's own; its test suite; decision DG-1; new text for every place that says the tool does not exist yet, e.g. `standard/process.md`, end of section 7.3, the README, and `1_constitution.md`, section 1. | TRC-1, TRC-2, TRC-3, TRC-4, TRC-5, TRC-6, TRC-7, TRC-8, TRC-11, TRC-12, QA-2 | — |
| 2 | M0 | `ci-workflows` | new (CI) | Planned | The workflow that following projects call to run the trace check at the version they name; the CI of this repository, which runs its tests and the trace check on itself; the protection of `main`. | TRC-9, TRC-10, QA-1, QA-3 | `trace-tool` |
| 3 | M0 | `version-1-0` | new (STANDARD) | Planned | The trial run: the trace tool run on the documents and tests of a real project that moves to the standard; the changes to the text that the tool shows to be needed, there and in this repository; specification items and test cases for the text, among them that text and tool agree on IDs, statuses and tables; how a release is made; version 1.0.0 (DEC-3). | STD-1, STD-2, STD-3, STD-4, STD-5, STD-6, STD-7, REL-1, REL-2, REL-3, REL-4, REL-5 | `trace-tool`, `ci-workflows` |
| 4 | M1 | `dependency-check` | new (DEPENDENCY) | Planned | The form of a table of dependencies on another project, as an optional part of the roadmap; its check against the requirements of that project at the version named (DEC-2). | DEP-1, DEP-2, DEP-3 | `version-1-0` |
| 5 | M2 | `project-template` | new (TEMPLATE) | Planned | A copier template (DEC-5): skeletons of the specification documents, the README and the instructions for coding agents; the CI workflow that runs the trace check; starting points for the workflows that run a project's own checks, on pull requests and at night (DEC-12); dependency updates, review settings, the pull request template and `.gitignore`; the permission for created files; a check that creates a project and runs the trace check on it. | TPL-1, TPL-2, TPL-3, TPL-4, REL-6 | `version-1-0` |

---

## 3 Decision gates

| ID | Question | Decided by | Waiting for it | State |
| -- | -------- | ---------- | -------------- | ----- |
| DG-1 | The programming language of the trace tool, and how a following project installs and runs it on a local computer at the version it names, also if the project is written in another language | `trace-tool` | `ci-workflows` | Open |

---

## 4 Settled decisions

| ID | Decision | Applies to | Date |
| -- | -------- | ---------- | ---- |
| DEC-1 | The text of the standard, the trace tool, the CI workflows and the project template are in one repository and are released together. A project then names one version. Extensions of a particular coding agent are kept elsewhere: they are personal and change more often. | all features | 2026-12-21 |
| DEC-2 | A tool belongs to this repository only if it is specific to no project. The check of a dependency table qualifies, since the standard will define that table; tests of one project's interface do not, and stay in the projects. | `dependency-check` | 2026-12-30 |
| DEC-3 | Releases carry versions 0.x until the trace tool has checked real documents, since the tool may show that the form of the documents has to change. Version 1.0.0 is released once the trace check passes on this repository and in the trial run, on a real project that moves to the standard at a 0.x version. | `version-1-0` | 2026-12-30 |
| DEC-4 | The trace tool consists of a common part and one reader per programming language. The common part reads the documents, checks the links and writes the report. It knows the tables, IDs and values that the standard defines (`standard/process.md`, sections 2.2, 3.2, 6 and 8), and reads a project's own scopes and test levels from its constitution. It knows no table or rule that only one project has. A reader finds the test functions in the test code and the test cases each of them names, since every language marks its tests differently: in Python with pytest, e.g. by `@pytest.mark.spec("IMPORT-T07")`; in Java with JUnit, e.g. by `@Tag("IMPORT-T07")`. A further language then needs only a further reader, not a second tool. The first reader is for pytest; others follow when a project needs them. | `trace-tool` | 2026-12-21 |
| DEC-5 | The project template is a copier template. copier creates a project and later brings changes of the template into it, keeping the project's own. | `project-template` | 2026-12-21 |
| DEC-6 | The standard defines only the test levels that every project shares, and a project adds its own (`standard/process.md`, section 3.2). A closed list would need a new version for each level a project invents; leaving all levels to the projects would define the common ones many times. | `trace-tool`, `version-1-0` | 2026-12-31 |
| DEC-7 | Every table of requirements has the column *Scope*, but each project chooses its values; the standard only suggests some (`standard/process.md`, section 1.2). What is to be met early and what later is then visible at the same place in every project, while the steps that make sense differ, e.g. an MVP or a series of releases. | `trace-tool`, `version-1-0` | 2026-12-31 |
| DEC-8 | Not every pull request needs an issue (`standard/process.md`, section 9). For small changes and automatic updates, an issue would only repeat the description of the pull request. | `version-1-0` | 2026-12-31 |
| DEC-9 | The optional rules forbid any use of private names in tests, not only replacing them (`standard/optional-rules.md`, rule 5). A test that reads or calls a private name also breaks when the inside of a unit is rebuilt. | `version-1-0` | 2026-12-31 |
| DEC-10 | The design documents hold only what the code does not show (`standard/process.md`, section 3.1). A full description of the built system repeats the code, goes stale unnoticed, and takes more effort to write and review than it is worth. The overall structure stays in them, since a new reader would otherwise have to work it out from the code. | `version-1-0` | 2027-01-01 |
| DEC-11 | A pull request needs a review but no approval; only requested changes block the merge (`standard/process.md`, section 9). On GitHub, authors cannot approve their own pull requests. In a project with a single maintainer, an approval could therefore only come from an automated reviewer, and that may not give one for every pull request. | `ci-workflows`, `version-1-0` | 2027-01-01 |
| DEC-12 | Following projects call only one workflow of this repository, the one that runs the trace check. Workflows for a project's own checks, e.g. its tests, its build or a nightly run, depend on its language and tools, so the project template brings a starting point for them, which the project adapts. | `ci-workflows`, `project-template` | 2027-01-01 |
| DEC-13 | Each project decides which of the optional rules it adopts (`standard/optional-rules.md`). The rules hardly depend on each other, and a project that cannot follow one of them would otherwise have to give up all. The price is that their numbers stay fixed, and that a reader has to look up which rules a project follows. | `version-1-0` | 2027-01-01 |
