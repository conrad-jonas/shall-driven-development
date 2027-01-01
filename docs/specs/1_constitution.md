# Shall-Driven Development: constitution

What this repository is for and the rules every change to it follows. The repository develops the
standard and follows it at the same time, so this document only holds what is special to it.

---

## 1 Purpose, goals and users

The repository develops a standard for specification-driven projects and what a project needs to
follow it: the text of the standard, a tool that checks a project's documents against it, a CI
workflow that runs the tool, and a project template. The text exists; the other parts are planned
(`6_roadmap.md`).

| # | Goal | Status |
| - | ---- | ------ |
| G1 | Give several projects one process, written once, that each follows at a version of its own choice | primary use case |
| G2 | Make the links between requirements, specification and tests reliable, by checking them automatically | primary use case |
| G3 | Let a new project start with the process in place, and an existing one move to a newer version with little work | primary use case |
| G4 | Be useful to projects of other people, in any programming language | architectural constraint |

**Users:** the people who maintain a project that follows the standard; its contributors; and
readers who want to understand how such a project is run.

## 2 Non-goals

- Requirements, roadmaps or product rules of the projects that follow the standard.
- Tools that are specific to one project or to the interface between two.
- Personal settings, and extensions of a particular coding agent.
- Managing work: issues, their assignment and boards stay with GitHub.

## 3 Design principles

1. **Each rule once.** A rule is stated in the text of the standard. The tool, the workflows and
   the template carry it out and refer to it.
2. **General.** The standard names no project that follows it. What only one project needs is that
   project's addition.
3. **Checked where possible.** A rule that a program can check is checked by the trace tool.
4. **Exact versions.** Text, tools, workflows and template carry one version, and nothing a
   project refers to changes under it.
5. **Small.** A rule or an option enters the standard when a project needs it, not before.

## 4 Architecture rules

| Folder | Content |
| ------ | ------- |
| `standard/` | the text of the standard: `process.md` and the optional part, `optional-rules.md` |
| `docs/specs/` | the specification of this repository, in the form the standard defines |

The planned features add the folders of the trace tool, the workflows and the template.

- The text of the standard is complete without the tool: a project can follow it by hand.
- The trace tool reads a project's files and depends on nothing else of the project.

## 5 Optional rules and definition of done

This repository adopts the optional rules of the standard (`standard/optional-rules.md`).

**Definition of done** for every change:

- A changed rule is changed everywhere at once: in the text, the trace tool and the template, as
  far as they exist.
- `CHANGELOG.md` names every change that a project following the standard can notice, and what the
  project has to do.
- The README and the specification documents are updated in the same change.

## 6 Process

This repository follows Shall-Driven Development, including its optional rules, as the
standard stands in the same commit, not at a released version. A change of the standard therefore
changes this repository's own documents with it. This is the only exception from
`standard/process.md`, section 1.1.

**Additions:** the definition of done (section 5). The repository uses only the four test levels of
the standard.

**Scope of the requirements:**

| Scope | Meaning |
| ----- | ------- |
| MVP | Part of version 1.0.0, the goal of milestone M0. |
| Later | Comes with a later milestone. |

## 7 Glossary

The terms of the process are defined in `standard/process.md`, section 10, those of the optional
rules in `standard/optional-rules.md`.

| Term | Meaning |
| ---- | ------- |
| **Following project** | A project whose constitution names a version of this standard. |
| **Project template** | Files from which a new project is created, and which can later bring newer versions of these files into the project. |
| **Reader** | The part of the trace tool that finds the test functions of one programming language and the test cases they name. |
| **Trace check** | The check of `standard/process.md`, section 7.3, run by the trace tool. |
| **Trial run** | A run of the trace tool on the documents and tests of a real project that moves to the standard, before version 1.0.0. |
