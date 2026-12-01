---
name: architecture-diagram
description: "Create, revise, review, or standardize technical architecture diagrams for any software system, including web, mobile, and enterprise applications, monoliths, microservices, distributed systems, API and event-driven integrations, data platforms, AI/ML systems, and infrastructure in any environment. Use for context, solution, logical, component, runtime, interaction, integration, data flow, deployment, network, and security views, especially when an editable draw.io diagram is requested."
---

# Architecture diagrams

Use this skill when the request concerns a technical architecture artifact or its diagram standards. Route generic flowcharts and other non-architecture draw.io requests to the official `drawio` skill. Project and user sources determine system facts and approved design decisions. This skill defines architecture views, semantics, visual standards, and review criteria. The [official draw.io skill](https://github.com/jgraph/drawio-mcp/blob/main/plugins/codex/drawio/skills/drawio/SKILL.md) owns authoring, shape discovery, conversion, layout, repair, and export mechanics.

## Establish the view

1. Identify the requested action, audience, scope, format, and source of truth. Check privacy and external-access constraints before choosing tools.
2. Choose the smallest useful set of named views. Use [architecture views](references/architecture-views.md) to choose scope or split views.
3. Extract confirmed elements, boundaries, and relationships for the chosen view. Consult [system semantics](references/system-semantics.md) as needed to distinguish responsibilities, runtime units, and flow types. Read only the relevant sections of [deployment environment semantics](references/environment-semantics.md) when actual placement, network topology, or platform-specific scopes affect the diagram. Separate current and proposed states. Label assumptions and optional or future scope. Surface material discrepancies and withhold affected claims when a safe assumption is unavailable.
4. Use [visual conventions](references/visual-conventions.md) to plan grouping, flow, connectors, and icons. Edit the existing source in place when requested. Preserve unrelated pages, stable IDs, established conventions, and positions where practical. For review-only requests, apply the relevant [acceptance checks](references/drawio-delivery.md#acceptance-checks) and stop after reporting findings with page, element, evidence, and suggested correction. Keep the original files intact.

## Author and verify

For draw.io work, explicitly load the official `drawio` skill alongside this one. Follow [draw.io delivery](references/drawio-delivery.md) for selecting Mermaid conversion or native XML, privacy, fallback, and acceptance checks.

Report affected files and pages, material assumptions, checks actually performed, and any blocked checks.
