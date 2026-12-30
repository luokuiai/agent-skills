# Layout patterns

Choose the shape by the question and available reading space. Use Archify's type router for the actual schema. The arrangements below describe relationships and reading order. Start with automatic placement for a new architecture and refine only where the rendered result obscures those relationships.

## Feature overview

Build a feature map that lets a reader find an entry point, a task they can perform, and its outcome. Use the product's own feature names in the reader's language.

1. Check the target version's navigation, screens, user guides, permissions, and enabled options. Collect each feature's entry point, intended user, action, result, and availability. Consolidate menu shortcuts that lead to the same task.
2. Choose the grouping that matches how readers find features. Use entry points for a product with several clients, roles for a permissions guide, or product areas for a catalog. When a feature appears in several places, describe it once unless the actions or results differ.
3. Give each group a heading and a short purpose. Give each feature a concise name and a second line with an action and observable result. For example, under **Order management**, pair **Shipment tracking** with *Enter an order number to see the latest delivery status*.
4. Mark optional, permission-dependent, and planned features in words wherever they affect scope. Keep these labels visible in static exports. Put longer edition or rollout notes in the caption.

### Choose the composition

- **Wide grid** (`architecture`). For a landscape page, try four or five columns with one group per column. Align the headers and give each distinct group a pale fill, matching heading, and line icon from the [overview palette](visual-style.md#overview-palette). Stack equal-width cards beneath them and use whitespace to separate columns. Let shorter columns end early. Leave peer cards unconnected. If automatic placement loses the grouping, use Archify's supported grid layout with one column per group.
- **Feature tree** (`tree`). Use this when readers need to trace a feature to one parent. Place the product at the left, groups in the middle, and features at the right. Emphasize group nodes, use lighter leaves, and connect siblings through their parent. For deeper levels, give the crowded group its own detail figure.
- **Module detail**. For a single module, keep its name from the overview and organize columns around questions readers ask about it, such as what is available, how to use it, and who can configure it. Include only questions relevant to that module.

Check the figure by tracing a user task from the group heading to its result at the intended reading width. Verify that a reader can identify what is available today without opening a tooltip. Compare variants against the same feature inventory so a layout change does not silently change product scope.

## Capability and product views

**Central overview.** When one surface coordinates several groups, give it about half the top row. Use the narrower sides for access and external collaboration when those roles exist. Show a small interaction or recognizable object in the center, then group the main actions beneath it. Put shared resources in a full-width band below. Use further bands only for distinct responsibilities that span the whole system. A single labeled link to a shared band can replace many crossing lines.

For a central overview with several supporting groups, frame the light blue center with sand on the left and lilac on the right. When shared resources and a supporting process both need space, split the next row roughly 60/40 between mint and apricot. Use blue-gray and lavender for full-width supporting bands. Omit unused regions and keep a group's color when it moves.

**Option comparison.** Give every option the same vertical sequence of information. Start with its name and decisive constraint, then a small path showing how it works, comparable details, and a one-line fit statement. Align these blocks across columns. Draw arrows inside each path only. Side-by-side alternatives do not imply a sequence.

## Architecture and runtime views

**Layers.** Stack horizontal bands in dependency order. Group peers within each layer. Place a cross-cutting concern beside the layers it affects, or in a shared strip with an explicit scope. Name the relationship when a reader might confuse containment with a call. Separate logical layers from deployment boundaries.

**Runtime topology.** Trace one representative request horizontally from origin through entry and processing to the result. Place checks above their caller and persistence below the component that reads or writes. For background work, show the handoff, queue, worker, and output where present. Label the point where the requester stops waiting. When a worker polls a queue, its request points toward the queue and the returned data travels toward the worker.

**Deployment.** Draw the default installation path first. Group running units by actual host, environment, or network boundary. Put optional deployments in a labeled side region and shared infrastructure outside the relevant service boundary. Keep independent options separate. Label an instance as scalable only when the deployment configuration and state model support it.

## Workflow and delivery views

| Question | Composition | Evidence to retain |
| --- | --- | --- |
| What changes in a process? | Align the original and revised paths in two lanes. Show reusable rules in a third lane only when they affect a specific step. | Same trigger and result, actions removed, remaining human decisions. |
| What happens on rejection or failure? | Put the successful path in `mainPath`. Branch from the exact decision or failing operation to a separate exception lane. | Distinguish rejection, retry, and terminal failure. Rejoin only where execution really resumes. |
| How does prepared data reach a reader? | Separate production and consumption into lanes joined at the stored result. For transformations and lineage, use `dataflow`. | Show the write, the read, and any access check before consumption. |
| What crosses an integration boundary? | Place the initiating system and receiver on opposite sides. Show alternate adapters as parallel routes only when they offer the same operation. | Label the request, authority to act, and source of the returned result. |
| What must each phase achieve? | Align stages across columns. Use one row per workstream or pair a delivery lane with a row of acceptance checks directly beneath each stage. | Write an observable result per cell. Use `timeline` when dates or elapsed time matter. |

For a crowded view, follow one path from beginning to end. Move details answering a different question to a companion figure. Keep the shared entry, handoff, or outcome named identically in both.
