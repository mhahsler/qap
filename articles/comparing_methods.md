# Comparing the Simulated Annealing and Robust Tabu Search Solvers

## Introduction

The **qap** package ([Hahsler 2026](#ref-Hahsler2026qap)) provides two
heuristics for the quadratic assignment problem (QAP), selected with the
`method` argument of
[`qap()`](https://michael.hahsler.net/qap/reference/qap.md):

- `"SA"`: the simulated annealing heuristic of Burkard and Rendl
  ([1984](#ref-Burkard1984)), and
- `"RoTS"`: the robust tabu search of Taillard
  ([1991](#ref-Taillard1991)).

This vignette compares them on instances of increasing size from QAPLIB
([Burkard et al. 1997](#ref-Burkard1997)), looking at the run time and
at the quality of the solution. Quality is the percentage by which the
objective value is above the known optimal (or best known) value stored
with the instance.

Run times depend on your machine and the results depend on the random
seed, so your numbers will differ from those shown here. Each comparison
below is a single seeded run on a small set of instances, so it
illustrates typical behavior rather than being a rigorous benchmark.

``` r

library(qap)
set.seed(2024)
```

## Comparison

To separate the effect of problem size from the effect of the instance
family, we use two QAPLIB families that each come in several sizes:

- `tai*a`: Taillard’s instances with uniformly random flows and
  distances, and
- `sko*`: the structured instances of Skorin-Kapov, where distances are
  Manhattan distances between grid locations.

Only symmetric instances can be used with
[`qap()`](https://michael.hahsler.net/qap/reference/qap.md). Each method
uses its default settings with 3 random restarts, and every instance is
solved twice with different random numbers. We report the mean over
these runs. For the larger instances the stored optimum is the best
known value, so a gap is relative to that value.

``` r

instances <- data.frame(
  instance = c(paste0("tai", c(20, 30, 40, 50, 60, 80, 100), "a"),
               paste0("sko", c(42, 49, 56, 64, 72, 81, 90)), "sko100a"),
  family = rep(c("tai*a", "sko*"), c(7, 8))
)
reps <- 3  # restarts per run
runs <- 2  # independent runs per instance and method

run <- function(p, method) {
  t(replicate(runs, {
    time <- system.time(a <- qap(p$A, p$B, method = method, rep = reps))[["elapsed"]]
    c(obj = unname(attr(a, "obj")), time = time)
  }))
}

res <- do.call(rbind, lapply(seq_len(nrow(instances)), function(i) {
  f <- instances$instance[i]
  p <- read_qaplib(system.file("qaplib", paste0(f, ".dat"), package = "qap"))
  sa <- run(p, "SA")
  ro <- run(p, "RoTS")
  data.frame(
    instance = f,
    family = instances$family[i],
    n = nrow(p$A),
    SA_gap = mean((sa[, "obj"] - p$opt) / p$opt * 100),
    RoTS_gap = mean((ro[, "obj"] - p$opt) / p$opt * 100),
    # system.time() resolves 1 ms; avoid zeros on the log scale
    SA_time = max(mean(sa[, "time"]), 0.001),
    RoTS_time = max(mean(ro[, "time"]), 0.001)
  )
}))
```

``` r

knitr::kable(res, digits = 3, row.names = FALSE,
  col.names = c("Instance", "Family", "n", "SA gap (%)", "RoTS gap (%)",
                "SA time (s)", "RoTS time (s)"))
```

| Instance | Family |   n | SA gap (%) | RoTS gap (%) | SA time (s) | RoTS time (s) |
|:---------|:-------|----:|-----------:|-------------:|------------:|--------------:|
| tai20a   | tai\*a |  20 |      4.525 |        0.283 |       0.002 |         0.015 |
| tai30a   | tai\*a |  30 |      5.093 |        0.635 |       0.001 |         0.049 |
| tai40a   | tai\*a |  40 |      4.374 |        1.139 |       0.002 |         0.121 |
| tai50a   | tai\*a |  50 |      5.478 |        1.508 |       0.002 |         0.237 |
| tai60a   | tai\*a |  60 |      4.530 |        1.596 |       0.004 |         0.412 |
| tai80a   | tai\*a |  80 |      4.135 |        1.535 |       0.008 |         1.000 |
| tai100a  | tai\*a | 100 |      3.314 |        1.278 |       0.025 |         1.979 |
| sko42    | sko\*  |  42 |      2.214 |        0.025 |       0.002 |         0.141 |
| sko49    | sko\*  |  49 |      2.741 |        0.098 |       0.003 |         0.224 |
| sko56    | sko\*  |  56 |      2.017 |        0.232 |       0.004 |         0.335 |
| sko64    | sko\*  |  64 |      2.612 |        0.118 |       0.005 |         0.534 |
| sko72    | sko\*  |  72 |      1.938 |        0.234 |       0.011 |         0.713 |
| sko81    | sko\*  |  81 |      1.458 |        0.214 |       0.019 |         1.032 |
| sko90    | sko\*  |  90 |      1.354 |        0.171 |       0.022 |         1.413 |
| sko100a  | sko\*  | 100 |      1.377 |        0.208 |       0.033 |         1.970 |

Run times are means over the runs for all restarts of one call to
[`qap()`](https://michael.hahsler.net/qap/reference/qap.md). Times below
1 ms are shown as 1 ms.

``` r

op <- par(mfrow = c(1, 2), mar = c(4, 4, 2, 1))
cols <- c(SA = 1, RoTS = 2)
pchs <- c("tai*a" = 1, "sko*" = 2)
ltys <- c("tai*a" = 1, "sko*" = 2)

plot_by_size <- function(what, ylab, main, log = "") {
  y <- paste0(names(cols), "_", what)
  r <- range(res[, y])
  # leave headroom at the top for the legend
  r[2] <- if (log == "y") r[2] * (r[2] / r[1])^0.35 else r[2] + 0.35 * diff(r)
  plot(range(res$n), r, type = "n", log = log,
       xlab = "n", ylab = ylab, main = main)
  for (fam in names(pchs)) for (m in names(cols)) {
    d <- res[res$family == fam, ]
    lines(d$n, d[[paste0(m, "_", what)]], type = "b",
          col = cols[m], pch = pchs[fam], lty = ltys[fam])
  }
  legend("top", bty = "n", cex = 0.8, ncol = 2,
         legend = c("SA", "tai*a", "RoTS", "sko*"),
         col = c(cols[1], 1, cols[2], 1), pch = c(NA, pchs[1], NA, pchs[2]),
         lty = c(1, ltys[1], 1, ltys[2]))
}

plot_by_size("gap", "gap above optimum (%)", "Solution quality")
plot_by_size("time", "seconds (log scale)", "Run time", log = "y")
```

![Solution gap and run time (log scale) of both solvers by instance size
for the tai\*a and sko\*
families.](comparing_methods_files/figure-html/unnamed-chunk-4-1.png)

``` r

par(op)
```

Simulated annealing finishes in milliseconds, even for 100 facilities,
and robust tabu search is roughly 50 to 300 times slower for 30 or more
facilities. The price is solution quality: SA is 1.4 to 5.5% above the
optimum, while RoTS stays within about 1.6% on the random `tai*a`
instances and within 0.3% on the structured `sko*` instances.

The gap of SA does **not** grow with the problem size. On the random
`tai*a` instances it fluctuates between 4 and 5.5% for up to 60
facilities and is lower for the largest instances. On the `sko*` family
it decreases from about 2.5% to about 1.4%. The gap of RoTS grows from
the smallest `tai*a` instances to about 60 facilities and then levels
off. With only two runs per instance the curves are noisy, so
single-instance differences of a few tenths of a percent should not be
over-interpreted. The difference between the two families is much larger
than the effect of the size within a family: the structured `sko*`
instances are easier for both heuristics than the random `tai*a`
instances.

The solution of SA can be modestly improved by tuning (increasing) `ft`
and `maxsteps`.

The run time of RoTS grows roughly cubically with `n`. Its cost per
iteration grows with the number of swap moves, which is quadratic in
`n`, and its default number of iterations grows linearly with `n`.

Larger QAPLIB instances such as `tai256c` (256 facilities) can be added
to `instances`, but a single tabu search restart then takes tens of
seconds, so we leave them out to keep this vignette fast to build.

## Recommendations

- Use `method = "SA"` when you need a good solution very quickly, for
  example as a starting point or inside a loop that solves many
  problems. Increase `rep` or `ft` and `maxsteps` to trade time for
  quality.
- Use `method = "RoTS"` when solution quality matters more than run
  time, or when you want better solutions from a single run. You can
  increase `iter` or `rep` for harder or larger instances.
- Compare the objective value with the known optimum for benchmark
  instances, and use [`set.seed()`](https://rdrr.io/r/base/Random.html)
  to make runs reproducible.

## References

Burkard, Rainer E., Stefan E. Karisch, and Franz Rendl. 1997. “QAPLIB –
a Quadratic Assignment Problem Library.” *Journal of Global
Optimization* 10 (4): 391–403.
<https://doi.org/10.1023/A:1008293323270>.

Burkard, Rainer E., and Franz Rendl. 1984. “A Thermodynamically
Motivated Simulation Procedure for Combinatorial Optimization Problems.”
*European Journal of Operational Research* 17 (2): 169–74.
<https://doi.org/10.1016/0377-2217(84)90231-5>.

Hahsler, Michael. 2026. *Qap: Heuristics for the Quadratic Assignment
Problem (QAP)*. <https://doi.org/10.32614/CRAN.package.qap>.

Taillard, Éric. 1991. “Robust Taboo Search for the Quadratic Assignment
Problem.” *Parallel Computing* 17 (4–5): 443–55.
<https://doi.org/10.1016/S0167-8191(05)80147-4>.
