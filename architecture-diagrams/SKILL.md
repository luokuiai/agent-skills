---
name: architecture-diagrams
description: Use Archify to plan, create, revise, and review diagrams for system architecture, products, and business processes. Use for product feature overviews, capability maps, comparisons, data flows, integrations, deployment views, roadmaps, and documentation.
---

# Architecture Diagrams with Archify

This skill is based on [Archify by tt-a1i](https://github.com/tt-a1i/archify). It adds guidance on choosing views, checking project evidence, and preparing diagrams for documentation. The separately installed `$archify` skill provides the diagram formats, renderer, validation, and export workflow.

State the question the reader should be able to answer in one sentence. Use it to choose the scope, view, and level of detail. Use the language requested by the user or the language of the target document for labels and captions.

When revising a diagram, locate its editable source. Preserve approved terminology, layout, and colors outside the requested changes.

## Establish the facts

- Derive participants, responsibilities, boundaries, and relationships from the target project's requirements, interviews, diagrams, and implementation. Keep track of the evidence for key relationships and resolve discrepancies by version and environment.
- Verify the current state against actual processes, code, inventories, or runtime configuration. Mark proposed changes clearly when combining current and planned states.
- Read each connection as an action from one participant to another. Use grouping or alignment for membership and shared ownership. Clarify uncertain relationships that would change the reader's conclusion.

## Choose the view

| Reader's question | View | Layout |
| --- | --- | --- |
| Which features can each user access and what can they do? | [Feature overview](references/layout-patterns.md#feature-overview) | Group user tasks by entry point, role, or product area. Use columns for scanning or a tree for hierarchy. |
| Which capabilities support the system? | Capability overview | Group capabilities by responsibility. Show shared resources once. |
| How do access modes differ? | Mode comparison | Align entry points, execution locations, and data ownership across modes. |
| Which option fits the task? | Options comparison | Compare triggers, constraints, processing, and outcomes along the same dimensions. |
| What changes in the process? | Before-and-after swimlanes | Align start and end states. Mark removed steps and remaining human decisions. |
| Where does data go? | Data flow | Trace sources, transformations, storage, consumers, and access boundaries. Distinguish control signals from data. |
| How do systems interact? | Integration | Show ownership, interfaces, callers, responses, and trust boundaries. |
| Who can manage what? | Governance | Map roles to actions and scopes. Mark authorization across boundaries. |
| What does each layer own? | Layered architecture | Group peers within layers and show dependency directions and cross-cutting concerns. |
| How does a request complete? | Runtime topology or sequence | Trace calls, asynchronous delivery, and processing. Use participant lanes when order matters. |
| What runs independently? | Service overview | Distinguish long-running processes, scheduled work, and external dependencies. |
| Where does it run and scale? | Deployment | Place instances within environment and infrastructure boundaries. Show persistent state and scaling constraints. |
| What comes next? | Roadmap | Align workstreams across phases and describe observable outcomes in each cell. |

For a series, start with an overview and split detailed views by reader question. Keep names and boundaries consistent. Verify how logical components map to processes and deployed instances.

Use [layout patterns](references/layout-patterns.md) to compose the chosen view. For document overviews, use a white canvas, softly tinted sections, matching headings and line icons, and consistent dark text. Apply the [visual style guide](references/visual-style.md) when assigning colors to groups. Keep the same roles and meanings across a series.

## Create the diagram with Archify

1. Read the installed `$archify` skill's `SKILL.md`. Follow its type router, schema, and authoring guidance. The views above describe reader needs. Map each to a supported type such as `architecture`, `workflow`, `sequence`, or `dataflow`.
2. Create or revise the Archify `candidate.json` using the project's facts. For code-backed diagrams, follow Archify's repository authoring guidance and include source evidence. Start new architecture diagrams with automatic layout and routing.
3. Run Archify's `finalize` workflow for the selected type. Include `--repo-root` for repository-backed diagrams. Use the validation report to repair the candidate and rerun `finalize` before delivery.

If Archify is unavailable, identify the missing dependency and distinguish any draft or review from a validated Archify artifact.

## Review and deliver

1. Check whether the subject, important differences, and outcome are clear without the surrounding prose. Trace each connection and verify its direction and boundary crossings. Check scaling claims against deployment evidence and shared-state constraints.
2. Inspect the rendered diagram at its intended reading width. Check the longest labels, arrow endpoints, crossings, and font coverage. Repair the editable source and render again after changes.
3. Preserve the editable Archify JSON and standalone HTML. For static images or Markdown, follow the [export and review guide](references/export-guidelines.md), including a check in the destination viewer.
