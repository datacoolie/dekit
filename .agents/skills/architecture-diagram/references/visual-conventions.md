# Visual conventions

## Layout and notation

- Follow the project's visual conventions and the selected notation. For new diagrams without a style guide, use a clear reading direction and align related elements. Use consistent spacing, more separation between groups, and room for headings and connectors. Group components by the scope the container names.
- Use legible labels, a quiet background, consistent icon scale, and a restrained accent where it helps identify scope or meaning. Keep icon aspect ratios. Use the service name and workload role where each helps identify the component. Check contrast, line weight, labels, and margins at the intended viewing or print size.
- Prefer orthogonal connectors when suitable. Attach each end to its intended component. Keep labels and arrowheads clear of crossings and unrelated nodes. Label the action or relationship when direction alone is ambiguous. Show protocol, sync mode, or direction only where established and useful.
- When the project or notation has no convention for these relationships, use solid for data or service interactions, dashed for control or identity, and dotted for dependency. Use a short legend when patterns or colors carry meaning. Convey the distinction in text as well. Label proposed or optional items independently of connector style. Show containment with a boundary and sequence with an ordered view when needed.

## Icons

1. Use a verified native draw.io shape that represents the exact service or role. Use the official skill's shape lookup with generic, provider-qualified terms such as `azure2`, `aws4`, or `cisco19`. Check the returned title and style against the target renderer and avoid inferring stencil identifiers. Use vendor branding only when the design identifies that vendor.
2. If a native shape is missing, stale, or depends on a runtime remote image, use a permitted official vendor SVG for the service. A search hit with a remote `image=` URL is an image reference. Check for a supported bundled form or embed a permitted asset before delivery.
3. Use an approved organization or product asset when it fits the role. Embed approved images in the source so another machine can open it without fetching them. Verify source, version or retrieval date, service match, and usage terms before adding a reusable asset to the repo.
4. Use a labeled generic shape when no verified portable icon is available. If lookup is blocked, reuse a previously verified local style or use the generic shape and report the reduced icon fidelity. Retrieve individual assets as needed. Confirm native library support by rendering in the target draw.io build.

Official SVG sources include [Azure](https://learn.microsoft.com/en-us/azure/architecture/icons/), [AWS](https://aws.amazon.com/architecture/icons/), [Fabric](https://learn.microsoft.com/en-us/fabric/fundamentals/icons), and [Microsoft Entra](https://learn.microsoft.com/en-us/entra/architecture/architecture-icons/).
