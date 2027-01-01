# KNIME Node Labeling System — Final Implementation Specification

## 1. Objective

Replace the existing long, recursively numbered node labels with a shorter, consistent hierarchical naming convention.

The purpose is to preserve the most important feature of the original system:

**A node's label must let me identify its logical location in the workflow without having to trace wires across the KNIME canvas.**

The new system must:

- Keep labels short (ideally 10 characters or fewer where practical).
- Identify the workflow.
- Identify the functional anchor (Reader, Joiner, Rule Engine, Statistics, Group Loop Start, Loop End).
- Identify the node's sequential position and branch ancestry.
- Work with linear chains, multiple branches, nested branches, joins, loops and optional alternatives.
- Remain consistent when workflows are extended.
- Be understandable from a small legend displayed in every workflow.

This is a logical navigation system, not an immutable node ID system.

## 2. Required label format

Use:

```
WW_ANCHOR.LOCATION
```

Examples:

```
03_RE2.1
03_RE2.7
03_RE2.a1
03_RE2.a3
03_RE2.ab2
03_J3.2
02_GLP1.a2
02_LE1.1
```

Meaning of each component:

- **WW** = Workflow number.
- **_** = Separates workflow from anchor.
- **ANCHOR** = Functional starting node.
- **.** = Separates anchor from location.
- **Letters** = Identify branch ancestry.
- **Numbers** = Identify sequential position.

Use uppercase letters for anchor types and lowercase letters for branches.

## 3. Anchor types and reset rules

The following node types establish new anchors:

- **CSV Reader** = prefix `R`, example `03_R1`.
- **Rule Engine** = prefix `RE`, example `03_RE2`.
- **Joiner** = prefix `J`, example `03_J1`.
- **Statistics** = prefix `S`, example `03_S1`.
- **Group Loop Start** = prefix `GLP`, example `02_GLP1`.
- **Loop End** = prefix `LE`, example `02_LE1`.

Number each anchor type sequentially within its workflow, independently of the other anchor types.

For example:

```
03_RE1, 03_RE2, 03_RE3
03_J1, 03_J2, 03_J3
02_GLP1, 02_GLP2
```

### Reset rules

A new anchor is established whenever a chain reaches one of the designated anchor node types.

Ordinary manipulation nodes do NOT establish new anchors.

Examples of ordinary nodes:

- Math Formula
- String Manipulation
- Column Filter
- Row Filter
- Sorter
- GroupBy
- Missing Value
- Rule-based Row Filter

These continue the existing anchor's location numbering.

**IMPORTANT:** A Rule Engine is an explicit reset point because of this project's established naming convention. Do not interpret every yellow manipulation node as an anchor.

A Joiner always establishes a new anchor, regardless of whether its inputs originate from different Readers or from two branches of the same Reader.

Do not use the Reader bit-mask sums to determine Joiner numbers. Number Joiners sequentially by their actual occurrence in the workflow.

## 4. Linear chains

Use a simple sequential counter for uninterrupted paths.

Examples:

```
03_RE2 → 03_RE2.1 → 03_RE2.2 → 03_RE2.3 → 03_RE2.4
```

Every successive ordinary node receives the next number.

Do NOT append another `-1` or another nested location level for every successive node.

This is the primary mechanism for eliminating excessively long labels.

## 5. Branches

Only introduce a branch identifier when the actual KNIME workflow splits into multiple paths.

Assign lowercase letters in a consistent spatial order:

- `a` = first branch (topmost, or leftmost if arranged horizontally).
- `b` = second branch.
- `c` = third branch.
- Continue alphabetically.

Each branch has its own local sequential counter.

Example: after `03_RE2`, the workflow splits.

Branch a:

```
03_RE2.a1
03_RE2.a2
03_RE2.a3
```

Branch b:

```
03_RE2.b1
03_RE2.b2
03_RE2.b3
```

The letter identifies the branch. The number identifies the node's position along that branch.

### Nested branches

If branch a splits again, extend the branch path.

Examples:

- `03_RE2.a` = first-level branch a.
- `03_RE2.aa1` = first node on sub-branch a of branch a.
- `03_RE2.ab1` = first node on sub-branch b of branch a.
- `03_RE2.ab2` = second node on that sub-branch.

Do not introduce additional letters unless an actual split occurs.

### Important

Do not confuse sequential nodes with branch depth.

A linear chain of seven nodes should end in `.7`, not `.1.1.1.1.1.1.1`.

## 6. Joiners and merges

Every Joiner receives its own new anchor.

Example:

- Input 1: `03_RE2.a3`
- Input 2: `03_RE4.2`
- Joiner: `03_J1`
- Following nodes: `03_J1.1`, `03_J1.2`, `03_J1.3`

The Joiner absorbs neither input's location code. It establishes a new logical starting point.

This rule applies even when:

- Both inputs originate from the same Reader.
- Both inputs originate from branches of the same Rule Engine.
- The inputs originate from different Readers.
- One input comes from a Loop End.
- The Joiner occurs several levels into an existing chain.

The Joiner's incoming connections provide its provenance. Its own anchor provides navigation for the resulting combined stream.

Apply the same principle to other genuine stream-merging nodes, such as Concatenate, if present. Treat them as a distinct anchor type only if they genuinely combine separate data streams. Do not classify ordinary two-input nodes as merges automatically.

## 7. Loops

Loops require explicit naming boundaries.

Use:

- `GLP` for Group Loop Start.
- `LE` for Loop End.

Example:

- Before loop: `02_J2.4`
- Loop Start: `02_GLP1`
- First branch inside loop: `02_GLP1.a1`, `02_GLP1.a2`, `02_GLP1.a3`
- Second branch inside loop: `02_GLP1.b1`, `02_GLP1.b2`
- Nested branch: `02_GLP1.ab1`
- Loop End: `02_LE1`
- After loop: `02_LE1.1`, `02_LE1.2`

The Loop Start establishes the inside-loop namespace.

The Loop End establishes a new outside-loop namespace.

Do not carry the internal loop branch labels beyond the Loop End.

If the workflow has multiple loops, number GLP and LE anchors sequentially within their respective types.

## 8. Optional alternatives

Retain the existing asterisk convention.

Examples:

- `01_R1.a3` = standard implementation.
- `01_R1.a3*` = optional alternative implementation at the same logical position.

The asterisk indicates a swap-in alternative, not an additional sequential node.

Do not assign a new branch letter merely because an optional alternative exists.

## 9. Numbering and future modifications

These codes represent logical workflow locations, not permanent node identities.

Apply the following rules:

- When adding a node to a linear chain, assign the next sequential number.
- When inserting a node into an existing linear chain, renumber the affected downstream nodes in that local chain to maintain consecutive numbering.
- When adding a new branch, assign the next available branch letter.
- Never reuse a previously allocated branch letter within the same anchor after a branch is deleted.
- When adding a new Joiner, assign the next sequential J number.
- When adding a new Rule Engine, assign the next sequential RE number.
- Never renumber unrelated anchors just because a new node is added elsewhere.
- Keep workflow prefixes consistent with the existing workflow numbers.

The goal is predictable logical navigation without extra renumbering across the entire workflow.

## 10. Node descriptions

Preserve the existing label structure:

- Line 1: New identification code.
- Lines 2 onwards: Short, plain-language description of what the node does.

Examples:

```
03_RE2.a3
Customer membership classification
```

```
03_J1.2
Join customer and transaction data
```

Do not replace descriptive text with codes. The code identifies the location; the description identifies the operation.

## 11. Migration of the existing four workflows

Apply this naming system to:

- 00_check
- 01_extract
- 02_mice
- 03_clean

Before changing any labels:

- Inspect the actual saved KNIME workflows.
- Identify every node and its actual connections.
- Identify all anchors, linear chains, branches, nested branches, joins and loop boundaries.
- Build a mapping from every existing label to its proposed replacement.
- Check that no two nodes within the same workflow receive the same code.
- Check that every branch identifier reflects the actual KNIME topology.
- Check that all incoming Joiner connections are correctly represented in the workflow structure.
- Identify ambiguous or exceptional cases rather than silently inventing a naming rule.

Do not mechanically convert existing suffixes into dots or letters. The old codes do not consistently distinguish sequential paths from actual branches.

Reconstruct the logical structure from the saved workflow connections.

### Required validation

Before applying the new labels, produce a complete old-code → new-code mapping for all four workflows.

Pay particular attention to the previously identified inconsistencies:

- `02-J2` joins two branches originating from `02-R1`.
- `03-J1` joins branches originating from `03-RE2`.
- `03-J4` joins R1 and R2 data.
- `03-J1-1` and `03-J1-1-1` are themselves Joiners.
- `02-J2-4-3` joins outputs from `02-LE1-1` and `02-LE2-1`.
- Some existing chains have skipped suffix levels.
- Existing branch numbering is not fully documented.

Resolve these based on actual workflow connections, not assumptions.

## 12. Presentation requirements

Presentation matters because these workflows are part of an academically assessed submission.

The new labels must:

- Be compact enough not to unnecessarily widen KNIME nodes.
- Use consistent punctuation and capitalization.
- Have predictable visual hierarchy.
- Be immediately understandable to someone reading the workflow.
- Preserve the short descriptions underneath each code.
- Avoid unnecessarily long labels and complicated notation.

Add a small legend annotation to each workflow explaining the naming system.

Use the same legend wording and formatting across all four workflows.

## 13. Implementation safeguards

Do not modify node configurations, ports, connections, execution settings, component logic or workflow functionality.

This task is a LABEL-ONLY MIGRATION.

Do not:

- Reconnect nodes.
- Change node settings.
- Delete or recreate nodes.
- Change node execution states.
- Modify data transformations.
- Change workflow logic.

Preserve the original workflows and create backups before applying modifications.

If any node's logical position is ambiguous, flag it for review rather than guessing.

## 14. Final deliverables

Provide:

- A complete old-code → new-code mapping for all four workflows.
- The updated workflows with new labels.
- A consistent legend annotation in each workflow.
- A list of any ambiguous cases and how they were resolved.
- Confirmation that all codes are unique within their respective workflows.
- Confirmation that no workflow logic, connections or node configurations were changed.
- Examples of the longest old labels and their new equivalents.

## Final acceptance test

The system is acceptable only if:

- A node can be located logically from its label without tracing the entire workflow.
- Linear chains do not produce recursively growing codes.
- Actual branches remain distinguishable.
- Nested branches remain distinguishable.
- Joiners establish new anchors.
- Loops have identifiable inside/outside boundaries.
- Optional alternatives are identifiable.
- All four workflows follow exactly the same naming rules.
- The legend is short enough to fit comfortably inside each workflow.

Do not sacrifice logical navigation merely to achieve the shortest possible label. The priority is the best balance between compactness, clarity, consistency and academic presentation.

## Legend text in every workflow

The grey "How to read the labels" box (Light Gray, #D1D5DB) holds the same text in all four workflows:

- How to read the labels:
- Code = WW_ANCHOR.LOCATION, e.g. 03_RE2.a3.
- WW = Workflow number, e.g. 03_clean.
- R = Reader.
- RE = Rule Engine.
- J = Joiner.
- S = Statistics.
- GLP = Group Loop Start.
- LE = Loop End.
- RE2 = Second rule engine. Each anchor type is numbered in order within the workflow.
- Each anchor starts a new code. Other nodes count on from the last anchor.
- .1, .2, .3 = Next node in a straight chain.
- .a1, .b1 = First node of branch a or b (a = top or left branch).
- .ab2 = Second node of sub-branch b of branch a.
- \* = Optional, can be swapped, e.g. 01_R1.a3\*.
- Lines under the code = What the node does.
