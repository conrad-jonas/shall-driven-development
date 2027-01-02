# Shall-Driven Development: requirements

Every requirement of this repository, implemented or not.

- **What a requirement is,** its priority and its status: `standard/process.md`, sections 3.1 and
  6.3. Its scope: `1_constitution.md`, section 6.
- **Status:** every requirement is Open, since no feature is merged yet. That includes the group
  STD: the text of the standard exists and is released in versions 0.x, but it is still being
  tried out until the trace tool has checked real documents against it, and `version-1-0` brings
  its specification items. The pull request that completes a feature also sets the new status of
  its requirements, e.g. Done (`standard/process.md`, sections 3.1 and 5).
- **IDs:** stable. Numbers missing from a group are retired and not reused.

## Requirement groups

| # | Group | Prefix | What it covers |
| - | ----- | ------ | -------------- |
| 1 | Text of the standard | STD | What the standard defines, and what it leaves to a project. |
| 2 | Traceability | TRC | Checking and reporting the links between requirements, specification and tests. |
| 3 | Versions and licence | REL | How the standard is released, and on which terms it can be used. |
| 4 | Dependencies between projects | DEP | Requirements of one project that rest on those of another. |
| 5 | Project template | TPL | Starting a project with the process in place, and keeping it current. |
| 6 | Quality | QA | The quality of this repository itself. |

---

## 1 Text of the standard (STD)

| ID | Requirement | Rationale | Prio | Scope | Status |
| -- | ----------- | --------- | ---- | ----- | ------ |
| STD-1 | The standard shall define which specification documents a project keeps, the role of each, and the form of the parts that link them. | Readers find the same thing in the same place in every project, and a program can read the links. | Must | MVP | Open |
| STD-2 | The standard shall define the way of a change from the need to the merged and documented result, with the states it passes through. | It must be clear at any time what comes next and what is finished. | Must | MVP | Open |
| STD-3 | The standard shall define the form of every ID, the permitted status values, and what happens to an ID whose subject is withdrawn or replaced. | IDs are cited in documents, tests, commits and issues, so they must stay unambiguous. | Must | MVP | Open |
| STD-4 | The standard shall define how changes are made with git and GitHub: branches, commits, pull requests, issues and reviews. | The history and the reviews are part of a project's documentation. | Must | MVP | Open |
| STD-5 | A project shall be able to define its own requirement topics, requirement scopes, capabilities, test levels, columns and rules without a change to the standard. | Projects differ in subject and technology. | Must | MVP | Open |
| STD-6 | The standard shall offer rules for code and tests, of which each project can adopt all, some or none. | The process also suits projects whose code follows other rules. | Must | MVP | Open |
| STD-7 | The standard shall hold nothing that is specific to one of the projects that follow it. | It speaks for none of them, and each can follow all of it. | Must | MVP | Open |

## 2 Traceability (TRC)

| ID | Requirement | Rationale | Prio | Scope | Status |
| -- | ----------- | --------- | ---- | ----- | ------ |
| TRC-1 | Errors in the links between requirements, specification items, test cases, tests and planned features shall be found automatically, each reported with the file and the ID or test concerned. | Links are written by hand, and a typo goes unnoticed. | Must | MVP | Open |
| TRC-2 | A report shall show for each requirement what satisfies and verifies it, implemented or planned, and what is missing. | The state of a project must be visible without reading all its documents. | Must | MVP | Open |
| TRC-3 | A requirement or test case whose stated status differs from the one the links give shall be reported as an error, except for a test case that a feature in progress changes. | A status written by hand becomes wrong with the next merge. | Must | MVP | Open |
| TRC-4 | The report shall show for each planned feature the known gaps it closes and the requirements whose status its merge changes. | It shows what a feature achieves before it is built. | Should | MVP | Open |
| TRC-5 | The report shall show the next free number of the specification items and test cases of each capability, never a retired one. | A new ID must not collide with one of another planned feature, or with one that older documents and commits cite. | Should | MVP | Open |
| TRC-6 | Which tests carry out a test case shall be read from the test code alone. | A separate list of them goes stale as soon as a test is added, renamed or removed. | Must | MVP | Open |
| TRC-7 | Support for the tests of a further programming language shall be possible without changing how the documents are read, checked and reported. | Following projects are written in different languages. | Must | MVP | Open |
| TRC-8 | The same documents and tests shall always give the same report. | Otherwise a change of the report says nothing about the project. | Must | MVP | Open |
| TRC-9 | The check shall run on a local computer and on every pull request of a following project, with the same result. | Errors should be found before the push, and must be found before the merge. | Must | MVP | Open |
| TRC-10 | A following project shall be able to use the check at the version of the standard it names, without keeping a copy of the program. | Copies drift apart, and a newer check could fail a project that follows an older version. | Must | MVP | Open |
| TRC-11 | A report that no longer matches the documents and tests shall be reported as an error. | A stale report misleads its readers. | Must | MVP | Open |
| TRC-12 | A value that neither the standard nor the project's constitution permits, e.g. an unknown status, scope or test level, shall be reported as an error. | A misspelt value would silently drop out of every list that is made from it. | Must | MVP | Open |

## 3 Versions and licence (REL)

| ID | Requirement | Rationale | Prio | Scope | Status |
| -- | ----------- | --------- | ---- | ----- | ------ |
| REL-1 | Each release shall contain, under one version, every part that exists by then: the text of the standard, the tools, the CI workflows and the template. | A project names one version and gets parts that fit each other. | Must | MVP | Open |
| REL-2 | The version number shall tell whether a project that meets the previous version may have to change something. | The effort of an update must be visible before it is started. | Must | MVP | Open |
| REL-3 | Each release shall state what changed and what a following project has to do. | Moving to a newer version is a reviewed change, and the review needs the reasons. | Must | MVP | Open |
| REL-4 | A released version shall never change. | A project relies on the text and the check it has reviewed. | Must | MVP | Open |
| REL-5 | Everyone shall be able to use, change and pass on the standard, its tools and its template under the MIT licence. | Without a licence, others may only look at a public repository. | Must | MVP | Open |
| REL-6 | The files that the template creates in a project shall carry no obligation, not even that of keeping a copyright notice. | A created project chooses its own licence. | Must | Later | Open |

## 4 Dependencies between projects (DEP)

| ID | Requirement | Rationale | Prio | Scope | Status |
| -- | ----------- | --------- | ---- | ----- | ------ |
| DEP-1 | A project shall be able to state on which requirements of another project its own requirements rest, and at which version of that project. | A system often relies on another one that is specified in the same way. | Should | Later | Open |
| DEP-2 | A stated dependency on a requirement that the other project does not have at that version shall be reported as an error. | Requirements are withdrawn, and their IDs disappear. | Should | Later | Open |
| DEP-3 | A Must that rests on a requirement of the other project that is not a Must shall be reported as an error. | What is not a Must may never be built. | Should | Later | Open |

## 5 Project template (TPL)

| ID | Requirement | Rationale | Prio | Scope | Status |
| -- | ----------- | --------- | ---- | ----- | ------ |
| TPL-1 | A new project shall be able to start from a template that brings the documents, the workflow that runs the trace check, and the repository files the standard asks for. | Setting them up by hand takes long and forgets parts. | Must | Later | Open |
| TPL-2 | An existing project shall be able to take over the template and its later versions without losing its own changes to the files. | The process changes while a project lives. | Must | Later | Open |
| TPL-3 | A newly created project shall pass the trace check without any change. | The first error a project sees should be its own. | Must | Later | Open |
| TPL-4 | The template shall bring a starting point for the CI workflows that run a project's own checks, on pull requests and at night: tests, build, code style and types, known vulnerabilities in dependencies, and the safety of the workflows themselves. | These workflows are much alike in all projects, but depend too much on language and tools to be shared unchanged. | Must | Later | Open |

## 6 Quality (QA)

| ID | Requirement | Rationale | Prio | Scope | Status |
| -- | ----------- | --------- | ---- | ----- | ------ |
| QA-1 | Every change of this repository shall pass the trace check of the standard as it stands in the same commit. | A rule that does not work here does not work elsewhere. | Must | MVP | Open |
| QA-2 | A test shall show every kind of error the trace check can report. | A check that silently finds nothing looks like a check that passes. | Must | MVP | Open |
| QA-3 | The CI workflows of this repository shall run the code of third parties only at exact, reviewed versions. | A changed action would run with the permissions of every following project. | Must | MVP | Open |
