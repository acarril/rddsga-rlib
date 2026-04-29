# rddsga

**Weighted Subgroup Analysis in Regression Discontinuity Designs**

An R package companion to the paper *Weighted Subgroup Analysis in RD Designs*. Implements inverse probability weighted (IPW) subgroup RD analysis: fits a propensity score model for subgroup membership within the bandwidth, constructs IPW weights so that observed moderators are balanced across subgroups at the cutoff, and estimates per-subgroup RD effects and their difference via weighted local polynomial regression.

## Installation

```r
# From GitHub
devtools::install_github("acarril/rddsga")
```

## Quick start

```r
library(rddsga)
data(rddsga_synth)

# Sharp RD with IPW balancing moderator m, bootstrap SEs
fit <- rddsga(
  y ~ m | sgroup,
  data    = rddsga_synth,
  running = ~ x,
  bwidth  = 0.5,
  bsreps  = 200,
  seed    = 42
)
print(fit)
summary(fit)   # also shows balance tables
```

## Main arguments

| Argument | Description |
|---|---|
| `formula` | `outcome ~ covariates \| subgroup` |
| `running` | One-sided formula or string naming the running variable |
| `bwidth` | Bandwidth (required) |
| `cutoff` | Cutoff value (default `0`) |
| `model` | `"rf"` (sharp/reduced form, default), `"fs"` (first stage), `"iv"` (fuzzy 2SLS) |
| `fuzzy` | Fuzzy treatment indicator (required for `"fs"` and `"iv"`) |
| `p` | Polynomial order (default `1`) |
| `kernel` | `"uniform"`, `"triangular"`, `"epanechnikov"` |
| `noipsw` | Skip IPW entirely |
| `m` | Weighting mode: `2` = both groups (default), `1` = ATT G=1, `0` = ATT G=0 |
| `bootstrap` | Bootstrap inference (default `TRUE`) |
| `bsreps` | Bootstrap replications (default `50`) |
| `seed` | RNG seed for reproducibility |

See `?rddsga` for the complete reference, and `vignette("rddsga-intro")` for a worked example.

## v2 roadmap

- `fixest` engine for speed
- Parallel bootstrap via `future`/`furrr`
- `broom::tidy.rddsga` and `broom::glance.rddsga`
- `plot.rddsga` — subgroup RD plot
- DiD design support

## Citation

If you use `rddsga`, please cite the companion paper (citation forthcoming).
