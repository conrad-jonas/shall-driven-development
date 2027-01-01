# Shall-Driven Development

A standard for specification-driven projects that focuses on requirements: they say what the
system *shall* do, and each can be followed to its specification and its tests, and back.

- **One process for several projects:** which documents a project keeps, how requirements,
  specification items and test cases refer to each other, and which workflow a change passes
  through, from the need to the merged pull request.
- **Pinned by version:** a project names the exact version it follows and moves to a newer one as
  a reviewed change.
- **Extensible:** a project adds its own topics, test levels and rules without changing the
  standard.

## Contents

| Part | State |
| ---- | ----- |
| [Process](standard/process.md): documents, IDs, statuses, workflow, traceability, git workflow | since 0.1.0 |
| [Optional rules](standard/optional-rules.md): testing rules | since 0.1.0 |
| Trace tool: checks the links between requirements, specification and tests, and reports the gaps | planned |
| CI workflow that runs the trace tool in a project | planned |
| Project template: creates a project that follows the standard, and keeps it current | planned |

The [roadmap](docs/specs/6_roadmap.md) has the details. Until version 1.0.0, the rules can still
change with every minor version; the [changelog](CHANGELOG.md) says what changed.

## Following the standard

A project names the version in its constitution, `docs/specs/1_constitution.md`:

> This project follows Shall-Driven Development 0.1.0, including its optional rules.

Each project decides which of the [optional rules](standard/optional-rules.md) it adopts: all, some
or none.

It then keeps the documents of [section 2](standard/process.md#2-documents) and states what it
adds to the standard ([section 1.2](standard/process.md#12-what-a-project-adds)).

The [releases](https://github.com/conrad-jonas/shall-driven-development/releases) hold the exact
text of each version. The files on `main` can already contain changes for the next one.

This repository follows its own standard: its [specification](docs/specs/1_constitution.md) is an
example of the documents.

## Development & agentic AI usage

Shall-Driven Development is developed with an AI coding agent, under human direction and approval:

- **Tools used:** [Claude Code](https://claude.com/claude-code) as the coding agent,
  [CodeRabbit](https://www.coderabbit.ai) as a reviewer of pull requests.
- **Agent responsibilities:** Claude Code writes most of the text of the standard, the documents
  (including the text of the specification), commits, issues, pull requests and answers to review
  comments, under the GitHub account `conrad-jonas`. It will also write most of the code and
  tests.
- **Automated review:** CodeRabbit reviews each of the agent's pull requests before it is merged.
- **Human oversight:** Jonas Conrad defines the requirements and the
  [specification](docs/specs), makes the decisions, reviews every change and every post before
  the agent pushes or posts it to this repository, and decides whether a pull request is merged.
- **Accountability:** Jonas Conrad is solely responsible for the security, quality and maintenance
  of this repository.

Commits are not marked as written with the agent; the descriptions of its pull requests are.

## License

[MIT](LICENSE)
