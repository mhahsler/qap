
# <img src="man/figures/logo.svg" align="right" height="139" /> R package qap - Heuristics for the Quadratic Assignment Problem (QAP)

[![Package on
CRAN](https://www.r-pkg.org/badges/version/qap)](https://CRAN.R-project.org/package=qap)
[![CRAN RStudio mirror
downloads](https://cranlogs.r-pkg.org/badges/qap)](https://CRAN.R-project.org/package=qap)
![License](https://img.shields.io/cran/l/qap) [![r-universe
status](https://mhahsler.r-universe.dev/badges/qap)](https://mhahsler.r-universe.dev/qap)

**Maintainer:** [Michael Hahsler](https://michael.hahsler.net)

## Introduction

This package implements heuristics for the [Quadratic Assignment Problem
(QAP)](https://en.wikipedia.org/wiki/Quadratic_assignment_problem). The
QAP was introduced as a facility location problem in operations research
([Koopmans and Beckmann 1957](#ref-Koopmans1957)). It also has
applications in data analysis, including cluster analysis and seriation
([Hubert and Schultz 1976](#ref-Hubert1976)).

The problem is NP-hard, and the package implements two heuristics:

- **Simulated annealing** described in Burkard and Rendl
  ([1984](#ref-Burkard1984))
- **Robust tabu search** described in Taillard
  ([1991](#ref-Taillard1991))

The package also contains a copy of the problem instances and solutions
from [QAPLIB](https://coral.ise.lehigh.edu/data-sets/qaplib/) ([Burkard
et al. 1997](#ref-Burkard1997)).

The following R packages use `qap`:
[seriation](https://CRAN.R-project.org/package=seriation)

To cite package ‘qap’ in publications use:

> Hahsler M (2026). *qap: Heuristics for the Quadratic Assignment
> Problem (QAP)*. <doi:10.32614/CRAN.package.qap>
> <https://doi.org/10.32614/CRAN.package.qap>. R package version 0.2-1,
> <https://CRAN.R-project.org/package=qap>.

    @Manual{,
      title = {qap: Heuristics for the Quadratic Assignment Problem (QAP)},
      author = {Michael Hahsler},
      year = {2026},
      note = {R package version 0.2-1},
      url = {https://CRAN.R-project.org/package=qap},
      doi = {10.32614/CRAN.package.qap},
    }

## Installation

**Stable CRAN version:** Install from within R with

``` r
install.packages("qap")
```

**Current development version:** Install from
[r-universe](https://mhahsler.r-universe.dev/qap) with

``` r
install.packages("qap",
    repos = c("https://mhahsler.r-universe.dev",
              "https://cloud.r-project.org/"))
```

## Usage

We load the `had20` QAPLIB problem. It contains flow and distance
matrices, a known optimal solution, and its objective value.

``` r
library(qap)
set.seed(1000)

p <- read_qaplib(system.file("qaplib", "had20.dat", package = "qap"))
p$solution
```

    ##  [1]  8 15 16 14 19  6  7 17  1 12 10 11  5 20  2  3  4  9 18 13

``` r
p$opt
```

    ## [1] 6922

We run the simulated annealing heuristic 10 times and use the best
solution.

``` r
a <- qap(p$A, p$B, rep = 10)
a
```

    ##  [1]  8 15 16 14 19  6  7 12  1 11 10  5  3 20  2 17  4  9 18 13
    ## attr(,"obj")
    ## [1] 6926

Compare the solution with the known optimum (percentage above optimum).

``` r
(attr(a, "obj") - p$opt)/p$opt * 100
```

    ## [1] 0.058

Robust tabu search (`method = "RoTS"`) is slower but often finds better
solutions.

``` r
a <- qap(p$A, p$B, method = "RoTS", rep = 10)
a
```

    ##  [1]  8 15  1  6 19 14  7 17 16 12 10 11  5 20  2  3  4  9 18 13
    ## attr(,"obj")
    ## [1] 6922

``` r
(attr(a, "obj") - p$opt)/p$opt * 100
```

    ## [1] 0

## References

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-Burkard1997" class="csl-entry">

Burkard, Rainer E., Stefan E. Karisch, and Franz Rendl. 1997. “QAPLIB –
a Quadratic Assignment Problem Library.” *Journal of Global
Optimization* 10 (4): 391–403.
<https://doi.org/10.1023/A:1008293323270>.

</div>

<div id="ref-Burkard1984" class="csl-entry">

Burkard, Rainer E., and Franz Rendl. 1984. “A Thermodynamically
Motivated Simulation Procedure for Combinatorial Optimization Problems.”
*European Journal of Operational Research* 17 (2): 169–74.
<https://doi.org/10.1016/0377-2217(84)90231-5>.

</div>

<div id="ref-Hubert1976" class="csl-entry">

Hubert, Lawrence, and James Schultz. 1976. “Quadratic Assignment as a
General Data Analysis Strategy.” *British Journal of Mathematical and
Statistical Psychology* 29 (2): 190–241.
<https://doi.org/10.1111/j.2044-8317.1976.tb00714.x>.

</div>

<div id="ref-Koopmans1957" class="csl-entry">

Koopmans, Tjalling C., and Martin Beckmann. 1957. “Assignment Problems
and the Location of Economic Activities.” *Econometrica* 25 (1): 53–76.
<https://doi.org/10.2307/1907742>.

</div>

<div id="ref-Taillard1991" class="csl-entry">

Taillard, Éric. 1991. “Robust Taboo Search for the Quadratic Assignment
Problem.” *Parallel Computing* 17 (4–5): 443–55.
<https://doi.org/10.1016/S0167-8191(05)80147-4>.

</div>

</div>
