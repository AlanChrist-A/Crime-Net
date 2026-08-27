# CRIMENET — BUILD DELIVERABLES
## TN Criminal Intelligence Graph Dashboard

Frame reference: E:\Screen_Recording_2026-08-27_100157_frames\ (studied before build —
Obsidian graph view: near-black bg, tiny grey/green dots, faint grey edges, hover
highlights connected edges in purple and fades everything else, plain white hover labels).

## STACK
Single file `index.html` — Sigma.js v3 + Graphology + forceatlas2 from unpkg CDN.
No build step. Opens in browser instantly, graph renders on first load.

## LAYOUT
- TOPBAR 48px: panel toggle + CRIMENET brand (left), search field aligned with the
  suspect cards below it (slides left with the panel when collapsed)
- SIDEBAR 300px, collapsible via the topbar toggle (graph takes the full width): dataset label, 2x2 stats grid, communities list, top risk nodes, role filters
- GRAPH CANVAS: fills remaining space, bg #0a0c10

## DATA
- Dataset label: "Tamil Nadu Organized Crime Network — Jan 2026"
- 90 nodes across 5 communities (18 each)
- 140 edges: intra-community + cross-community bridges + 5 predicted (dashed)
- Communities: 0 Sand Mafia (#c0392b) · 1 Coastal Smuggling (#d4a017) ·
  2 Financial Crime (#2980b9) · 3 Drug Trafficking (#27ae60) · 4 Political Nexus (#8e44ad)

## VISUAL RULES
- Node size = pagerank*12+3; flagged +4 and brighter community color
- Edge default rgba(139,148,158,0.12), size weight*1.5; predicted dashed size 0.8
- Hover: cross-fades over 260ms (no pop-in) — colours are interpolated frame by
  frame from resting to highlight. Non-neighbours fade to rgba(60,60,60,0.2),
  unrelated edges to rgba(110,110,120,0.02), connected edges ramp to
  rgba(147,112,219,0.9) at size 2.6, labels appear past 30% of the fade
- Physics: forceAtlas2 assign 150 iters (slowDown 8, gravity 1, scalingRatio 3,
  barnesHutOptimize true), then camera ratio 1.2

## INTERACTIONS
- Search: match label/alias/location, camera flies to node, brighten, dim rest
- Click node: dossier panel (right 16px, top 64px) — name, role badge, location,
  risk bar, community, aliases, FLAGGED badge, connection count, close X
- Community row click: lifts that cluster out on its own — the sub-graph is re-run
  through ForceAtlas2 and centred, every other node/edge hidden. Click again (or the
  banner X) to fly back to the full layout.
- Top-risk row click: fly camera + open dossier
- Role checkboxes: show/hide node role types
- LINK (dossier button): BFS assigns each reachable node its shortest-hop level and
  parent; DFS post-order places the tree in columns (one column per hop), children
  stacked and each parent vertically centred on its children. Depth stepper 1-6
  (default 3) sets how many hops the NEXT Link expands. The tree is shown
  ALONE — every node and edge outside it is hidden, so there is no background clutter.
  Tree edges purple; cross-community edges are kept, since a tree deliberately
  ignores community boundaries. Banner shows the root's name only.
  "Reset layout" / banner X returns every node to the ForceAtlas2 positions.
  LINK honours the active role filters.
- INCREMENTAL NARROWING: the first Link fixes that node as the PRIMARY suspect and
  root. Pressing Link on any node already in the tree ("Link from here") grows that
  node's branch in place — the primary stays root, and already-placed nodes keep
  their level and parent, so the trail never rearranges underneath the officer.
  Linking a node outside the tree starts a fresh investigation.
- SUSPECT STACK (left, floating, scrollable): one card per suspect expanded from,
  labelled PRIMARY / SECONDARY / TERTIARY / 4TH… in order. Each card carries name,
  role badge, FLAGGED, location, tree level, direct-link count, risk bar and
  community. Clicking a card flies to that node and reopens its dossier.

## COPY
Plain-language labels throughout: Suspects / Connections / Networks / High Risk,
"Crime Networks", "Most Wanted", "Filter by Role", "contacts", "primary / step N".
Node labels are drawn centred BENEATH each node (custom defaultDrawNodeLabel) with
a dark halo, and the hover layer uses the same renderer so no opaque box is painted
behind the text.

## COLOR PALETTE
bg-primary #0a0c10 · bg-panel #0d1117 · bg-card #161b22 · border-subtle #21262d
border-card #30363d · text-primary #e6edf3 · text-muted #8b949e · text-dimmed #484f58
accent-red #f85149 · accent-amber #d29922 · accent-blue #388bfd · accent-green #3fb950
accent-purple #8957e5 · node-hover-edge rgba(147,112,219,0.85)

## DONE WHEN
Opens in browser, dark everywhere, 90 nodes in 5 clusters, hover glow/fade,
click dossier, search fly-to, community isolate, edge toggles,
LINK builds a hierarchical tree from any suspect, zero console errors.
