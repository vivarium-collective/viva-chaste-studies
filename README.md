# viva-chaste-studies

[![read-only workbench](https://img.shields.io/badge/read--only_workbench-live-2ea44f)](https://vivaworkbench.org/app/?data=https%3A%2F%2Fvivarium-collective.github.io%2Fviva-chaste-studies%2Fworkbench)

Studies and investigations built on [viva-chaste](https://github.com/vivarium-collective/viva-chaste)
(the Chaste cell-based engine). The simulator is the standalone **engine-provider**
package `pbg_chaste`, which lives in the viva-chaste repo; this workspace holds only
the **investigation content** and pins the simulator per study for reproducibility.

This is the studies half of the viva-chaste sim/studies split (the same inversion
as `viva-munk` / `viva-munk-studies` and `viva-cpm` / `viva-cpm-studies`): the
`pbg_chaste` package stays in viva-chaste as the engine-provider, and the
investigation moved here.

## Investigation

### `cellbased-comparison-2017`

A reproduction of the Osborne et al. (2017) comparison of cell-based modelling
frameworks, run through the `pbg_chaste` wrapper. Four studies:

| Study | What it shows |
|---|---|
| `cbc-01-cxx-reference-baseline` | Native Chaste (C++) cell-sorting reference runs across the Potts / overlapping-spheres / vertex / node frameworks |
| `cbc-02-onlattice-wrapper-extension` | Extending the wrapper to the on-lattice (Potts) framework — heterotypic boundary, ghost nodes, cell labelling |
| `cbc-03-random-motion-equivalence` | Diffusion-force vs. random-motion equivalence across frameworks |
| `cbc-04-cell-sorting-reproduction` | PyChaste reproduction of the C++ cell-sorting baseline (fractional boundary length declines, interface reduced) |

Each `study.yaml` pins the simulator under `simulator: {package: pbg-chaste, ref: "0.1.0", registry: git}`.
The study `composite:` dotted paths (`pbg_chaste.composites.sorting.sorting_potts`,
`…sorting_overlapping_spheres`, `…sorting_vertex`) resolve from the pinned `pbg_chaste`
install.

## Run / browse

```bash
uv sync                                   # installs the pinned pbg-chaste + workbench + discovery-engine
vivarium-workbench serve --workspace .    # browse the investigation, studies, and results
```

Running the studies additionally needs the **`chaste/pychaste` Docker image** (the
Chaste engine runs in Docker, not as a pip dependency — see the viva-chaste repo).
The composite generators resolve from the pinned install without Docker; executing a
run invokes the Docker engine.

## Relationship to the simulator

`pbg_chaste` is kept 100% intact in [viva-chaste](https://github.com/vivarium-collective/viva-chaste);
only this investigation moved here. viva-chaste stays the engine-provider; this
workspace *uses* it, pinned per study.
