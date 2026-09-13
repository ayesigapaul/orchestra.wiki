# Orchestra

A multi-tenant SaaS governance and connectivity layer for enterprise AI agents. It is not an agent
framework: model providers, LangGraph and MCP are commodity rails, and Orchestra owns the control
surface over them. That surface is identity, policy, approval, audit, connectivity, workflow
definition and metering.

> Deterministic where determinism matters. Agentic where judgment matters. Governed at every step.

**This wiki points; the repository decides.** Every decision, contract and rule lives in the
repository, where it is reviewed and versioned. A page here that disagrees with the repository is
wrong, so fix the page.

## Start here

1. [`CLAUDE.md`](https://github.com/ayesigapaul/orchestra/blob/main/CLAUDE.md) holds the decisions
   already made, the working rules and the commands, on one page.
2. [`docs/README.md`](https://github.com/ayesigapaul/orchestra/blob/main/docs/README.md) explains
   how the specification set is organised, and where it stands.
3. [The ADR index](https://github.com/ayesigapaul/orchestra/blob/main/docs/adr/README.md) lists every
   architectural decision, and what superseded what.
4. [`docs/GLOSSARY.md`](https://github.com/ayesigapaul/orchestra/blob/main/docs/GLOSSARY.md) is the
   fixed vocabulary. A synonym for a defined term is a defect.
5. [`CONTRIBUTING.md`](https://github.com/ayesigapaul/orchestra/blob/main/CONTRIBUTING.md) covers
   branches, commits, pull requests, labels and milestones.

## Where things are

| You want | Go to |
| --- | --- |
| The published documentation | [orchestra-28364c7e.mintlify.site](https://orchestra-28364c7e.mintlify.site/section-index), built from [`docs/`](https://github.com/ayesigapaul/orchestra/tree/main/docs) |
| The HTTP APIs, to try in Postman, Insomnia or Bruno | [`docs/30-protocol/openapi/`](https://github.com/ayesigapaul/orchestra/tree/main/docs/30-protocol/openapi) |
| What is being worked on | [The project board](https://github.com/users/ayesigapaul/projects/1) |
| What gates what | [Milestones](https://github.com/ayesigapaul/orchestra/milestones), defined in [`docs/70-delivery/milestones.md`](https://github.com/ayesigapaul/orchestra/blob/main/docs/70-delivery/milestones.md) |
| The services, each an independent project | [`services/`](https://github.com/ayesigapaul/orchestra/tree/main/services) |
| The local stack | [`infra/compose/`](https://github.com/ayesigapaul/orchestra/tree/main/infra/compose) |

## In this wiki

- [[Getting Started]] takes you from a fresh clone to a passing local stack.
- [[How Work Flows]] follows a change from an idea to a merge, with `main` still green.
- [[Project Board]] explains the board's fields and views, and the triage routine.
