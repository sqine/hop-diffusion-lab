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

```
h_v^(k+1) = ( h_v^(k) + Σ_{u∈N(v)} h_u^(k) ) / (1 + deg(v))
```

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

```
Var(k) = (1/N) Σ_v ‖h_v^(k) − mean(H^(k))‖²
```

This variance splits exactly into a **within-cluster** and a
**between-cluster** component (an ANOVA decomposition). Within-cluster
differences disappear within a few hops, but since only a handful of bridge
edges connect the clusters, between-cluster differences fade much more
slowly — so on some graphs the clusters stay visibly distinct for quite a
while even as hops keep accumulating. The update matrix `P = D⁻¹(A+I)` is an
aperiodic stochastic matrix on a connected graph, so by the Perron-Frobenius
theorem every node's value converges to exactly the same number as k→∞ —
only the *rate* of that convergence depends on the graph's spectral gap
(tied directly to how few bridge edges connect the clusters).

## Features

- **Dual-graph view**: the same graph shown twice, side by side, with no
  mode switch — the left copy colors by feature value (over-smoothing) and
  the right copy colors by reachability. The left graph encodes feature
  magnitude purely as lightness within one blue hue (contrast-stretched
  across the 10th-90th percentile of the k=0 values); the right graph shows,
  in color and glow, how many hops it takes to reach each node from the
  chosen source. Clicking a node in either graph changes the source node and
  updates every chart below.
- **Node aura (built into the reachability graph)**: around the source node,
  nodes that just became reachable glow brightly (the frontier) while
  already-settled nodes glow faintly. Beneath each graph, a per-node strip
  shows the same information as a single row of cells — on the left, how much
  the feature-value colors have blended together; on the right, how many
  hops each node took to be reached (gray cells mean "not reached yet").
- **Three curated presets, plus fully random graphs**: "Fast mixing",
  "Typical", and "Slow mixing" are three hand-picked seeds (chosen by
  surveying thousands of random graphs for how quickly diversity decays)
  that reliably show three different qualitative stories. "Randomize" keeps
  generating a fresh random graph on every click, exactly as before.
- **Information diversity / reach-fraction charts**: these two curves, shown
  side by side as k increases, make it easy to see when information has
  fully reached the graph versus how much longer over-smoothing keeps
  progressing after that. The k range runs from 0 to 180, far enough that
  even the slowest-mixing random graph fully converges by the end.
- **Log-scale toggle**: on a linear scale, anything under 1% looks like
  zero; switching to log scale turns the ongoing exponential decay into a
  straight line you can actually read.
- **Within- vs. between-cluster variance chart**: splits the total variance
  into its two components so you can directly compare how much faster
  within-cluster differences fade compared to between-cluster ones.
- Click any node in either graph to make it the source node, or hit
  "Randomize" to try a new seed and see whether the same pattern holds.
- Supports both light and dark mode.

Free to modify and reuse unless stated otherwise.
