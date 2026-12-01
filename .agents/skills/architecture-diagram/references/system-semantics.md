# System semantics

Name each element by its role in the view. Add implementation names when they are confirmed and useful. Reuse one label for the same element across views. Distinguish a workload's design from the running instances that fulfill it.

| Building block | Meaning to preserve |
|---|---|
| Actor, client, or external system | Who initiates, consumes, or owns an interaction across the system boundary. |
| Capability, module, component, or service | A responsibility at the chosen abstraction. Check whether it is internal to a deployable or separately operated. |
| Process, instance, worker, or job | The running or scheduled unit that does the work. Show multiplicity only when confirmed and relevant. |
| Interface, endpoint, or channel | The contract or medium through which participants communicate. Distinguish a callable API, queue, topic, or stream when the design does. |
| Data store, artifact, or dataset | The state or information resource, with the owning writer or producer and readers where relevant. |
| Boundary | What is grouped by system scope, ownership, execution, network reachability, or trust. Name the property the boundary represents. |

## Relationships

- **Dependency and interaction.** Point dependencies from dependent to dependency. For calls, point from caller to callee. Show responses and order when the scenario needs them. Identify synchronous or asynchronous behavior only when established.
- **Data and events.** Point payload flow from source or producer toward consumer, even when the consumer initiates the request. Add a channel when it explains fan-out, buffering, or ownership. Show the confirmed read, write, publish, delivery, or transformation. Separate actual data movement from orchestration, control, identity, and dependency edges.
- **Ownership, containment, and placement.** Keep logical membership, ownership, and runtime placement distinct. An internal module implies a responsibility inside its application, while a separate running instance or host needs evidence. Shared governance, quality, security, or observability can span multiple parts of the system.
