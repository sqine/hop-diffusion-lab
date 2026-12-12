# Hop Diffusion Lab

An interactive visualization that lets you run a graph neural network's
**message passing** yourself, watching k-hop information reachability and
**over-smoothing** happen side by side. It's plain HTML/CSS/JS — no build
step or server, just open it in a browser.

## Preview

Open `index.html` in a browser. To check it out locally without deploying
anywhere:

```bash
git clone <this repo's URL>
cd hop-diffusion-lab
open index.html   # macOS. Windows: start index.html, Linux: xdg-open index.html
```

## What this demo shows

36 nodes are split into 3 clusters (12 each), connected across clusters by
only 4 bridge edges. At every hop `k`, every node updates itself by
**averaging itself with its neighbors** — the same rule as mean message
passing with a self-loop.

$$h_v^{(k+1)} = \frac{h_v^{(k)} + \sum_{u \in N(v)} h_u^{(k)}}{1 + \deg(v)}$$

Repeating this rule produces two effects at once.

- **Reachability**: `h_v^(k)` is determined only by the initial values of
  nodes within k hops of v. Information reaches the whole graph after only
  about as many hops as the graph's diameter (typically 5-6).
- **Over-smoothing**: but push k well past the diameter, and the three
  originally distinct clusters converge onto a single, connectivity-weighted
  average for the whole graph — eventually becoming indistinguishable.

"Information diversity retained" is the variance of the feature vectors,
shown as a percentage of its k=0 value (plain statistical variance, not
Fisher information — effectively the same quantity as the Dirichlet energy
that GNN papers commonly use):

$$\mathrm{Var}(k) = \frac{1}{N} \sum_v \left\| h_v^{(k)} - \mathrm{mean}(H^{(k)}) \right\|^2$$

This variance splits exactly into a **within-cluster** and a
**between-cluster** component (an ANOVA decomposition). Within-cluster
differences disappear within a few hops, but since only a handful of bridge
edges connect the clusters, between-cluster differences fade much more
slowly — so on some graphs the clusters stay visibly distinct for quite a
while even as hops keep accumulating. The update matrix $P = D^{-1}(A + I)$ is an
aperiodic stochastic matrix on a connected graph, so by the Perron-Frobenius
theorem every node's value converges to exactly the same number as k→∞ —
only the *rate* of that convergence depends on the graph's spectral gap
(tied directly to how few bridge edges connect the clusters).

## Features

- Dual-graph view: feature-value color (over-smoothing) and reachability
  color, side by side, always both visible. Click any node in either graph
  to make it the source.
- Node aura and per-node strips showing arrival order and blend progress.
- Three curated presets (Fast mixing / Typical / Slow mixing) plus a
  "Randomize" button for fully random graphs.
- Information diversity and reach-fraction charts, with a log-scale toggle
  and a within- vs. between-cluster variance breakdown.
- Light and dark mode.

Free to modify and reuse unless stated otherwise.
