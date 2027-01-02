# Shall-Driven Development: process

How a project that follows this standard gets from a need to a change that is implemented, tested
and documented: which documents it keeps, how they refer to each other, and which workflow a
change passes through. The name comes from the word its requirements are written with: "The
system *shall* …".

The standard has two parts. This one applies to every project that follows the standard. Of the
second, [optional-rules.md](optional-rules.md), only the rules apply that a project adopts. Every
optional file of the standard has a name that starts with `optional-`.

---

## 1 Following the standard

### 1.1 Naming the version

A project follows one exact version of the standard. Its `1_constitution.md` names that version
and says which of the optional rules the project adopts: all, some or none. A project that adopts
all of them writes, for example:

> This project follows Shall-Driven Development 1.2.0, including its optional rules.

One that adopts only some names them instead, e.g. "including its optional rules 1 to 4".

The project's documents then stand alone together with that version: they do not repeat the
standard's rules, and they refer to its sections by file and number, e.g. "`process.md`, section
4.2".

Following a newer version is a change like any other: the constitution, the documents and the
checks move to it together, in one pull request or in one planned feature.

When a project adopts the standard, the planned features it has already reviewed (Ready or In
progress, section 4.3) may keep a `2_design.md` that holds more than sections 3.1 and 8.2 allow.
Shortening it would save nothing and need another review. What is merged into `4_design.md` is
limited as for every feature (section 5, step 2).

### 1.2 What a project adds

The constitution states what the project adds to the standard:

- **Rules for code and tests:** which of the optional rules of the standard it adopts, and its own
  rules.
- **Its own test levels** (section 3.2), if any.
- **The values of the column *Scope*** of its requirements (section 6.3). The scope says roughly
  when a requirement is to be met, so that a reader sees it without looking up the planned feature
  and its milestone. The project chooses the values and defines each in a table, e.g. by the
  milestones it covers. Two suggestions:
  - *MVP* for what belongs to the minimum viable product, the first version that is useful to its
    users, and *Later* for the rest;
  - version numbers, e.g. *1.0* and *2.0*, in a project that plans by releases.
- **Any other rule of its own.** It may add to the standard or be stricter, but not contradict
  it.

Two further things are the project's own, and are defined where they are used: the topics of its
requirements, in the table of requirement groups of `2_requirements.md`, and its capabilities, in
the table of capabilities of `3_specs.md`.

A table may have more columns than section 2.2 lists, and a document more sections and tables
than this standard names.

### 1.3 Versions

The text of the standard, its tools, its CI workflows and its project template are released
together, under one version MAJOR.MINOR.PATCH. A part that is still to be developed is missing until
a later version adds it; `CHANGELOG.md` says which parts a version lacks. The version tells a
project what a newer release asks of it:

| Part | Raised when | Example |
| ---- | ----------- | ------- |
| MAJOR | a project that meets the old version can fail a rule or a check of the new one | a status is renamed |
| MINOR | something is added or becomes less strict, and projects can ignore it | a new optional section |
| PATCH | a correction changes no rule | a clearer sentence |

A new optional rule raises MINOR, since a project can leave it out, even one that has adopted all
optional rules so far. An optional rule that becomes stricter raises MAJOR, since it binds every
project that has adopted it.

While the major version is 0, the rules are still being tried out, and a minor version may change
them too.

A release is a git tag, e.g. `v1.2.0`, that is never moved. A project refers to it exactly: the
constitution by the full version, a CI workflow by the full commit SHA of the tag with the
version as a comment, the template by the tag. There are no tags that move, such as `v1`.

## 2 Documents

### 2.1 The document set

All documents are in `docs/specs/`.

| Document | Role |
| -------- | ---- |
| `1_constitution.md` | what the project is for, and the rules every change follows: purpose, goals, users, non-goals, design principles, architecture rules, the version of this standard and what the project adds to it, glossary |
| `2_requirements.md` | every requirement, implemented or not: what stakeholders need and why, solution-neutral, with priority, scope and status |
| `3_specs.md` | status quo: the specification of the implemented system, one chapter per capability |
| `4_design.md` | status quo: what the code does not show about how the implemented system is built, e.g. its overall structure, the design decisions in force and the known limitations |
| `5_test.md` | status quo: test approach and test cases, each Implemented or Missing |
| `6_roadmap.md` | milestones and the order of the planned features; decision gates, and the settled decisions that no other document records |
| `7_traceability.md` | generated: requirement → specification → test, plus gap lists |
| `planned_features/<nn>_<feature>/1_specs.md` | the specification changes of a planned feature |
| `planned_features/<nn>_<feature>/2_design.md` | the design of that change: its decisions, its split into issues, and what an implementer would otherwise have to guess |
| `planned_features/<nn>_<feature>/3_test.md` | its test case changes |
| `archive/<nn>_<feature>/` | planned features after they were merged or dropped (section 6.2), with the same three files |

A new project starts with `1_constitution.md`, `2_requirements.md` and `6_roadmap.md`. The first
feature that is merged creates `3_specs.md`, `4_design.md` and `5_test.md`. `7_traceability.md` is
created with the first run of the trace tool (section 7).

### 2.2 Tables

The links between the documents are kept in tables, which the trace tool reads. It finds a column
by its name, so the names below are fixed; the order of the columns is not.

| Where | Rows | Columns |
| ----- | ---- | ------- |
| `1_constitution.md` | the values of the requirements' scope | `Scope`, `Meaning` |
| `1_constitution.md` | the project's own test levels | `Level`, `Carried out by`, `What it checks` |
| `2_requirements.md` | requirement groups | `#`, `Group`, `Prefix`, `What it covers` |
| `2_requirements.md` | requirements | `ID`, `Requirement`, `Rationale`, `Prio`, `Scope`, `Status` |
| `3_specs.md` | capabilities | `#`, `Code`, `Capability` |
| `3_specs.md` | specification items | `ID`, `Specification`, `Satisfies` |
| `3_specs.md`, section "Known gaps" of each chapter | known gaps | `Gap`, `Requirement`, `Closed by` |
| `4_design.md`, section "Known limitations" of each chapter | known limitations | `Limitation`, `Effect`, `Planned change` |
| `4_design.md` | design decisions in force | `Decision`, `Reason`, `Consequence` |
| `5_test.md` | test cases | `ID`, `Test case`, `Verifies`, `Level`, `Status` |
| `6_roadmap.md` | milestones | `Milestone`, `Name`, `Goal` |
| `6_roadmap.md` | planned features | `#`, `Milestone`, `Feature`, `Kind`, `State`, `Scope`, `Requirements`, `Depends on` |
| `6_roadmap.md` | decision gates | `ID`, `Question`, `Decided by`, `Waiting for it`, `State` |
| `6_roadmap.md` | settled decisions | `ID`, `Decision`, `Applies to`, `Date` |

Section 8 gives the tables of a planned feature's files.

- A table is recognised by its document and its column names, so a document may hold other tables
  as well.
- Several values in a cell are separated by commas, and each ID is written in full: "IMPORT-S02,
  IMPORT-S11", not "IMPORT-S02, S11".
- The name of a planned feature stands in backticks.
- A cell without a value holds "—".

### 2.3 Writing

- **The documents stand alone.** They define every rule and term of the project themselves or
  through this standard, never by pointing to another project. Another system appears only as what
  it is to the project, e.g. a data source or a dependency.
- **They state what happens, not who does it.** Tracked files and commit messages do not name the
  person or the coding agent that carries out a task: "the branch is merged", not "you merge the
  branch". Two things are not meant: roles of the product, e.g. "the user starts an import", and a
  section of the README that discloses how the project is developed, e.g. with a coding agent.
- **Each fact is stated once,** in the document where it belongs. Others refer to it.
- **A planned feature is cited by its name,** never by its number or folder, since the number
  changes with the roadmap order.

## 3 Requirement, specification, design, test

### 3.1 The four kinds of statement

- **A requirement** states what a stakeholder needs and why.
  - It is solution-neutral: it names no classes, functions, tables, libraries or formats, unless
    the choice itself is what is required, e.g. a REST interface or a particular licence.
  - It is atomic and verifiable, and phrased with *shall*, about the system or a part of it, e.g.
    "The system shall …", "An import shall …", "The user shall be able to …".
  - Its status follows from `3_specs.md`: **Open** if no specification item there satisfies it;
    **Partial** if one does and a known gap cites it; **Done** if one does and no known gap
    cites it. Planned items do not change the status before they are merged. The
    status therefore changes only together with `3_specs.md`, usually in the pull request that
    completes a planned feature (section 5).
- **A specification item** states concrete, observable behaviour: interfaces, inputs and outputs,
  rules, limits, errors, stored data. It names the requirements it satisfies.
- **A known gap** (`3_specs.md`, at the end of each chapter) is a place where the implemented
  behaviour falls short of a requirement. It names the requirements it falls short of and exactly
  one planned feature that closes it. A shortfall that several features close is split into one
  gap per feature, each describing its own part.
- **The design** holds what the code does not show about how the specification is realised: the
  overall structure, the options considered and the reasons for the choice, what the code relies
  on, and settings outside the code.
  - It does not retell the code. Such text takes effort to write and to review, and goes stale
    unnoticed.
  - **Belongs in it:** "An import reads a record right after writing it. It may do so because the
    database applies each write before it confirms it." The code does not show that it relies on
    this.
  - **Does not:** "The setup creates the tables for customers, orders and invoices, in this
    order." The code says so itself.
  - A shortcoming of the design that no requirement covers, e.g. duplicated code, is a **known
    limitation** (`4_design.md`), not a known gap.
- **A test case** describes a check in given/when/then form. It names the specification items it
  verifies and its level.

### 3.2 Test levels

A test level says what a test case needs and what carries it out. There are two kinds:

- **Carried out by tests:** test functions carry it out, and each names the ID of the test case
  (section 7.1).
- **Carried out otherwise:** something other than a test function carries it out, e.g. a setting,
  a CI job or a recorded run. The text of the test case names it, in parentheses at its end.

The standard defines four levels:

| Level | Carried out by | What it checks |
| ----- | -------------- | -------------- |
| unit | tests | logic, with everything outside the process replaced |
| integration | tests | behaviour together with a real external part, e.g. a database |
| static | other | the code itself, without running it, e.g. by a linter or a type checker |
| ci | other | what a run of the CI workflows shows, e.g. that a failing test blocks the merge, or that the built package installs |

A project adds its own levels in its constitution, in a table with the same columns and one of the
same two values under *Carried out by*, "tests" or "other", e.g.:

- *live*, carried out by tests, for tests against a real external service;
- *configuration*, carried out otherwise, for a guarantee that a setting gives, e.g. that a test
  run fails below a certain coverage.

A test case with several levels lists them, e.g. "unit, integration".

### 3.3 Completeness

- Every requirement is satisfied by at least one specification item, implemented or planned, or
  is assigned to a planned feature not yet written (`6_roadmap.md`).
- Every specification item satisfies at least one requirement.
- Every implemented specification item is verified by at least one test case.

## 4 Workflow

### 4.1 From a need to the merged feature

1. **New need:** requirements are added or changed in `2_requirements.md`. A requirement says only
   what is needed. The change to the system that meets the need is planned separately, as a
   planned feature.
2. **Plan:** every new or changed requirement that the implemented system does not fully meet is
   assigned to a planned feature in `6_roadmap.md`. If none there fits, a new one is entered with
   its milestone, scope, requirements and dependencies.
   - **Example, new requirement:** "The user shall be able to export the results." No planned
     feature fits, so the new feature `result-export` is entered.
   - **Example, changed requirement:** "An import of a million records shall take at most one
     minute", until now five. The feature `faster-imports` is already planned and fits, so the
     requirement is added to its row.
   - Steps 1 and 2 are done in one pull request, since every requirement needs a specification
     item or a planned feature (section 3.3).
   - If a specification item in `3_specs.md` satisfies the changed requirement, but no longer
     fully, a known gap is added there that names the feature, e.g. "An import of a million
     records takes up to five minutes". The status becomes Partial (section 3.1).
   - One feature can meet several requirements that belong together. If one requirement needs
     several features, the first of them to be merged adds a known gap for each of the others.
   - If the implemented system already meets a new requirement, no feature is needed. The
     specification items that satisfy it then name it.
   - A feature is named after the capability it introduces, e.g. `rest-api`, or after the change if
     it only changes existing capabilities, e.g. `faster-imports`.
   - Its number is its position in the roadmap order, two digits, e.g. `05`. When the order
     changes, the numbers follow.
3. **Write and review:** the features of one milestone are written together, each as
   `planned_features/<nn>_<feature>/` with `1_specs.md`, `2_design.md` and `3_test.md` (section
   8), and reviewed one at a time. The decisions a feature needs are taken while it is written,
   before the text that depends on them, and recorded in its `2_design.md`. The review covers them
   too.
4. **Issues:** the feature is split into GitHub issues that reference its specification and test
   IDs.
5. **Implement:** one branch and one pull request per issue (section 9).
6. **Complete:** the pull request that completes the feature also merges it into the global files
   (section 5). Until then, the global files describe the system without the feature, and what is
   already merged of it is described only by the feature's own files.

### 4.2 Milestones

**One milestone at a time.** The features of a milestone are implemented and merged before the
features of the next milestone are written, so that each milestone is written against the code as
it is. Before a milestone is written, the roadmap rows of all remaining milestones are reviewed:
re-scoped, reordered or dropped. A feature whose design depends on a spike or a decision gate of
another feature in its milestone is written once that outcome is known.

**Exit criterion.** A milestone is finished when all its features are Merged, the required checks
pass on `main`, the check of the trace tool (section 7.3) among them, and the README and the user
documentation describe the behaviour as it is.

### 4.3 Planned features in the roadmap

| State | Meaning |
| ----- | ------- |
| Planned | a row in `6_roadmap.md`, not written yet |
| Draft | being written |
| Ready | reviewed; may be implemented |
| In progress | issues exist and work has started |
| Merged | in the global files, folder archived; the row gives the date, e.g. "Merged (2026-05-17)" |
| Dropped | given up as a Draft or later; no longer in the roadmap (section 6.2) |

- **A Planned feature** has a full row. Its requirements are those of the known gaps that name it
  and those assigned to it when it was planned. All of them count as assigned to the feature.
  Writing the feature may add or drop some.
- **A written feature** (Draft to Merged) keeps its row with its position, milestone, name, state
  and requirements, the last as in the header of its `1_specs.md`. Kind, scope and dependencies
  are in its files, so its row holds "—" there.
- **Kind** is "new" for a feature that introduces a capability, with the capability's code in
  parentheses if it is known, and "change" for one that changes existing capabilities.

### 4.4 Decisions

- **A decision gate** (`DG-<n>`) is a design question that is decided while a certain planned
  feature is written. Its states:

  | State | Meaning |
  | ----- | ------- |
  | Open | not decided yet |
  | Decided | the `2_design.md` of the deciding feature records the choice and the reason |
  | Settled | the deciding feature is merged, and `4_design.md` records the decision; the row gives the date |

- **A settled decision** (`DEC-<n>`) is taken before the features it binds are written, and no
  other document records it. A feature that applies it cites it in its `2_design.md`. Once that
  feature is merged, `4_design.md` records what is then in force. The row stays, since the features
  cite its ID.
- **A decision of a single feature** is recorded only in that feature's `2_design.md`. Once the
  feature is merged, `4_design.md` records what is then in force.

## 5 Merge checklist

Completing a planned feature merges its three files into the global ones:

1. **`1_specs.md` into `3_specs.md`:**
   - ADDED items are appended to their capability chapter; a new capability gets a new chapter and
     a row in the table of capabilities;
   - MODIFIED items replace the text, keeping the ID;
   - REMOVED items are deleted;
   - the rows of "Known gaps" the feature closes are removed, and the rows it changes or adds are
     applied.
2. **`2_design.md` into `4_design.md`:** what stays true after the merge and the code does not show
   (section 3.1). Changed sections are replaced, a new capability gets a new chapter if there is
   anything to say about it, decision outcomes go to "Design decisions in force", and the rows of
   "Known limitations" the feature removes are deleted.
3. **`3_test.md` into `5_test.md`,** in the same way. The status becomes Implemented once the test
   case is carried out as its level says (section 3.2).
4. **`2_requirements.md`:** the status of each requirement the feature changes.
5. **Archive:** the state in the header of its `1_specs.md` becomes Merged with the date, and the
   folder moves to `archive/`, keeping its name.
6. **Roadmap:** in `6_roadmap.md`, the feature's state becomes Merged with the date, and its
   decision gates are Settled.
7. **Trace:** `7_traceability.md` is regenerated, and the check of the trace tool passes (section
   7.3).

## 6 IDs and status values

### 6.1 IDs

| Kind | Format | Example | Defined in |
| ---- | ------ | ------- | ---------- |
| Requirement | `<TOPIC>-<n>` | `IMP-5` | `2_requirements.md` |
| Specification item | `<CAPABILITY>-S<nn>` | `IMPORT-S04` | `3_specs.md` or a planned `1_specs.md` |
| Test case | `<CAPABILITY>-T<nn>` | `IMPORT-T07` | `5_test.md` or a planned `3_test.md` |
| Milestone | `M<n>` | `M5` | `6_roadmap.md` |
| Decision gate | `DG-<n>` | `DG-3` | `6_roadmap.md` |
| Settled decision | `DEC-<n>` | `DEC-12` | `6_roadmap.md` |
| Planned feature | `<nn>_<name>`, *nn* its position in the roadmap order | `05_faster-imports` | `6_roadmap.md` |

- A topic is a prefix of the table of requirement groups. A capability is a code of the table of
  capabilities, or a new one that a planned feature names in its header, e.g. "Kind: new
  (EXPORT)". Both consist of capital letters. `DG`, `DEC` and `M` are neither.
- A planned feature takes new IDs from the namespace of the capability where the item will land,
  so after a merge every ID matches its chapter.

### 6.2 Withdrawn and replaced IDs

An ID is never reused, and never given to something else; only the number of a planned feature
follows the roadmap order (section 4.1). What is no longer valid is deleted, and its number is
retired:

- **A withdrawn requirement:** its row is deleted. The introduction of `2_requirements.md` states
  that numbers missing from a group are retired and not reused.
- **A removed specification item or test case:** the same.
- **A replaced decision gate:** its row is deleted when a settled decision takes its place, and
  the new row says so, e.g. "Replaces decision gate DG-4".
- **A replaced settled decision:** the same, and every citation outside `archive/` then names the
  new decision.
- **A dropped milestone:** the others keep their numbers, and a gap remains.
- **A dropped planned feature:** its row is deleted. From the state Draft on, its folder also moves
  to `archive/`, so that the numbers of its specification items and test cases stay known. The
  header of its `1_specs.md` then says Dropped with the date, and its *Why* the reason. What is
  already merged of it is removed from the code first. The requirements and known gaps assigned to
  it go to another feature, or the requirements are changed or withdrawn. Every other reference to
  it or its IDs outside `archive/` is changed too, e.g. in a known limitation or a decision gate.

The introduction of `6_roadmap.md` states the same for its missing numbers.

### 6.3 Status values

| Where | Values |
| ----- | ------ |
| Requirement priority | Must, Should, Could, Arch (an architectural constraint: not built now, but no design may block it) |
| Requirement scope | the values the constitution defines (section 1.2); "—" for Arch |
| Requirement status | Open, Partial, Done |
| Planned specification and test changes | ADDED, MODIFIED `<ID>`, REMOVED `<ID>` |
| Test cases | Missing, Implemented |
| Planned features | Planned, Draft, Ready, In progress, Merged, Dropped |
| Decision gates | Open, Decided, Settled |

A status holds the value alone, except for the date after Merged, Dropped and Settled. What is
missing from a Partial requirement is stated in the known gaps that cite it.

## 7 Traceability

### 7.1 Links

Links are maintained in one direction only, where the knowledge arises:

- a specification item lists the requirements it satisfies (`Satisfies`);
- a test case lists the specification items it verifies (`Verifies`);
- a test function carries the IDs of the test cases it carries out, in a form that suits its
  programming language, e.g. a marker.

The design has no such links. It holds only what the code does not show (section 3.1), so many
specification items have no design text, and a missing link would say nothing. A chapter of
`4_design.md` about a capability belongs to the chapter of `3_specs.md` with the same capability.

### 7.2 Report

`7_traceability.md` is generated from these links; nobody edits it by hand. It shows:

- **the matrix:** requirement → specification items (implemented, planned) → test cases;
- **the tests** that carry out each test case;
- **gaps,** which are states of the work, not errors:
  - requirements without an implemented specification item, each with the planned feature it is
    assigned to;
  - implemented specification items without an implemented test case;
- **the next free ID** per capability: one above the highest number ever used, in the global files,
  the planned features or `archive/`;
- **per planned feature:** the known gaps it closes, and each requirement whose status its merge
  changes, before and after, with the features before it merged first.

### 7.3 Check

CI runs a check on every pull request, which fails on an error in the links. It does not check
`archive/` or the requirements in the roadmap row of a Merged feature: both stay as they were when
the feature was merged or dropped, and may cite IDs that were retired later. In `archive/`, it only
looks for IDs that are used again. The errors are:

- **IDs:**
  - an ID that is defined twice, or cited but defined nowhere, except the ID a settled decision
    says it replaces (section 6.2);
  - a MODIFIED or REMOVED item whose ID does not exist;
  - an ADDED item with a retired ID, i.e. one that an archived feature added or a merged one removed
    (section 6.2);
- **completeness:** a breach of section 3.3;
- **values:**
  - a value that section 6.3 does not permit, a scope that the constitution does not define, or a
    test level that neither section 3.2 nor the constitution defines;
  - a status that differs from what the links give: of a requirement (section 3.1), or of a test
    case in `5_test.md` that tests carry out, unless a feature in progress changes it;
- **tests:** a test function that names no test case;
- **planned features:**
  - a known gap that names no planned feature, or more than one;
  - a known gap or known limitation that names a feature the roadmap does not list, or one that is
    Merged;
  - a folder of `planned_features/` whose feature the roadmap does not list, or whose number is not
    the feature's position there;
  - a Draft, Ready or In progress feature without a folder there;
  - a state or requirements that differ between the roadmap and the header of `1_specs.md`;
  - a header whose requirements are not those the feature works on (section 8.1);
- **report:** a `7_traceability.md` that is not up to date.

The trace tool, which writes the report and runs the check, will be developed in the repository of
this standard. Until a release contains it, a project has no `7_traceability.md`, and the links are
checked by hand in the review of each pull request. That review then takes the place of the report
and the check wherever this standard asks for them, as in the exit criterion of a milestone (section
4.2) and in the merge checklist (section 5, step 7).

## 8 Files of a planned feature

Each fact is stated once, in the file where it belongs. What the trace tool derives (section 7.2)
is not written by hand.

### 8.1 `1_specs.md`

- **Header:** the state, the milestone, the kind with the capabilities concerned, the requirements
  the feature works on, and the features it depends on. It is one paragraph that starts with
  "State:", its parts separated by " · "; a part without a value holds "—":

  ```
  State: Ready · Milestone: M2 · Kind: change (IMPORT) · Requirements: IMP-5, IMP-7 ·
  Depends on: `rest-api`
  ```

  The feature works on a requirement if its merge changes the requirement's status, or closes or
  changes one of its known gaps. A requirement with several known gaps may thus be Partial before
  and after the merge and is still listed.
- **Why:** the problem the feature solves, in a few lines.
- **Specification changes:** tables `Change | ID | Specification | Satisfies`, grouped by topic.
  ADDED and MODIFIED items carry their full text, REMOVED items their ID.
- **Known gaps changed,** if any: a table `3_specs.md | Today | After the merge | Requirement |
  Closed by`, whose first column names the section of the gap.
- **Known gaps added,** if any: a table `3_specs.md | Gap | Requirement | Closed by`.
- **Known gaps closed** are not listed. Each known gap already names the feature that closes it,
  under *Closed by* in `3_specs.md` or in the `1_specs.md` of an earlier planned feature, and the
  trace tool collects them from there.
- **Not done:** a table `Item | Where | Why` of what the feature leaves out. *Where* is another
  feature, or "nowhere: dropped".

### 8.2 `2_design.md`

- **Overview:** the parts of the change and the files each touches.
- **Design per part:** only for a part where an implementer would otherwise have to guess, e.g. an
  order of steps that matters. Left out if there is none.
- **Decisions:** a table `Decision | Choice | Options considered | Reason`, the only place a
  decision of the feature is recorded. A measurement that supports a decision appears there as a
  one-line conclusion.
- **Implementation:** a table `# | Issue | Covers` of the GitHub issues, one branch and pull
  request each, with the IDs each covers, and their order.
- **Open questions.**
- **Changes to `4_design.md` on merge:** the numbers of the sections that change, and the rows of
  "Known limitations" the feature removes.

### 8.3 `3_test.md`

Tables `Change | ID | Test case | Verifies | Level | Status`, grouped as in `1_specs.md`. An ADDED
test case is Missing. A MODIFIED one is Missing if its tests must be added or changed, and
Implemented if they stay as they are.

### 8.4 Features that build on each other

A MODIFIED item builds on the text of the features before it in roadmap order. A feature may
correct the files of a Ready feature, in a commit of its own.

## 9 Git workflow

- **Branches:** apart from its root commit, `main` only receives merges. Every change is made on a
  branch named `feature/…`, `fix/…`, `test/…`, `refactor/…`, `chore/…` or, for the specification
  documents, `docs/…`, and merged with a merge commit (`git merge --no-ff`).
- **Commits:** one per logical change, with a subject line and a short prose body wrapped at about
  70 columns.
- **Pull requests:** once the repository is on GitHub, every branch is merged through a pull
  request. It needs a GitHub issue of its own only if the work is:
  - part of a planned feature (section 4.1);
  - a bug that is not fixed right away, or that affects behaviour or stored data; or
  - an open question without a decision.

  Other work needs none, e.g. small changes to documents, configuration or CI, bugs fixed right
  away that affect neither behaviour nor stored data, and automatic updates of dependencies.
- **A pull request without an issue** says in its description why the change is made, and carries
  the labels and the milestone itself.
- **Assignee, milestone, labels:** every issue and pull request gets them, where GitHub allows it
  and it makes sense: the label of the planned feature the work belongs to, and any other label
  that fits, e.g. `bug` or `documentation`. The issues listed under "Implementation" in a planned
  feature's `2_design.md` have the type `Task`.
- **Review:** every pull request is reviewed by a reviewer other than its author. Each review
  comment is answered in its thread: a comment that holds is fixed on the branch, and the answer
  names the commit; one that does not is answered with the reason. The pull request is merged only
  once every comment has its answer. An approval is not required, but if the reviewer has requested
  changes, the merge also waits until they approve, or until the request is dismissed with the
  reason stated in the pull request.
- **Instructions for coding agents** that apply to every contributor are tracked. Personal
  instructions and settings are not; `.gitignore` lists them.

## 10 Terms

| Term | Meaning |
| ---- | ------- |
| **Archive** | `docs/specs/archive/`: planned features that were merged into the global files, kept for their reasoning, and dropped ones, kept for their IDs as well. |
| **Capability** | A coherent area of behaviour, e.g. importing data. It is a chapter of `3_specs.md` and `5_test.md`, and of `4_design.md` if its design needs one, and its code is the prefix of specification and test IDs. |
| **Check, required check** | The result of a CI job on a pull request. A *required* check must pass before the pull request can be merged. |
| **CI** | Continuous integration: checks that run automatically on every pull request. |
| **Constitution** | `1_constitution.md`: the project's purpose, principles and rules, which every change follows. |
| **Global files** | `2_requirements.md` to `6_roadmap.md`, as opposed to the files of a planned feature. |
| **Planned feature** | A change described in `planned_features/<nn>_<feature>/`, or, before it is written, a row in `6_roadmap.md`: a new capability, or changes to existing ones. |
| **Scope** | Of a requirement: roughly when it is to be met (section 1.2). Of a planned feature: what it contains. |
| **Solution-neutral** | Stating what is needed without saying how it is met. |
| **Spike** | A short, time-boxed experiment that answers a question a design depends on. Its code is not kept. |
| **Status quo** | The behaviour and design implemented today, without the features still in progress (section 4.1, step 6), described in `3_specs.md`, `4_design.md` and `5_test.md`. |
| **Trace tool** | The program that reads the documents and the tests, writes `7_traceability.md` and checks the links (section 7). |
