# Architecture views

Choose a view by the question the audience needs to answer. Name pages by scope and purpose. Use the same component names across pages. Separate current and proposed states when overlaying them would obscure which relationships exist.

| View | Audience question | Show | Example |
|---|---|---|---|
| Context | What is in scope and who interacts with it? | The system as one unit, its actors and external dependencies, and their main interactions. | A customer uses a booking portal which relies on an external identity service. |
| Solution | How do the major parts solve the problem? | Major applications, capabilities, external services, and their main handoffs. | A mobile client, claims service, and back-office application support claim submission and review. |
| Logical | Which responsibilities and contracts structure the design? | Responsibility boundaries, logical interfaces, and dependency direction. | A recommendation capability reads a catalog through a catalog interface. |
| Component | How is a specific implementation organized? | Modules or components inside the selected application or service, their interfaces, and dependencies. | Billing and orders are modules inside a single application. |
| Runtime | Which running units cooperate, and how? | Processes, workers, instances, and their runtime communication or concurrency where relevant. | A serving process dispatches inference work to a worker process. |
| Interaction | What happens in one scenario, and in what order? | Participants, messages, sequence, and relevant alternatives or responses. | A checkout request reserves stock before it confirms the order. |
| Integration | How does information cross an application or system boundary? | Interfaces or channels, producer and consumer roles, contracts, and ownership handoffs. | An order system publishes an event to a topic consumed by billing and fulfillment. |
| Data flow | Where does information originate, change, persist, and get consumed? | Payloads, sources and sinks, transformations, storage, and material lineage. | An ingestion job copies source files into a lakehouse used for training. |
| Deployment | Where do the running units execute? | Confirmed runtime placement, hosts or managed services, infrastructure scopes, and environment. | A worker runs in a private subnet and writes objects to a regional managed store. |
| Network | Which endpoints are reachable and by what path? | Relevant segments, ingress and egress, intermediary hops, and link termination. | An on-premises router forwards traffic to a cloud router over a private circuit. |
| Security | Which boundaries are crossed and where are controls applied? | Trust zones, security-sensitive flows, identity, and control or enforcement points supported by evidence. | A client crosses a trust boundary where a gateway validates its token. |

Use a separate page when combining questions would obscure a relationship such as module dependency, request order, or network reachability. Combine adjacent views when one audience needs both answers and the relationship types stay clear. If scopes intersect without nesting, use labels or separate views. Mark proposed or optional items where they appear.
