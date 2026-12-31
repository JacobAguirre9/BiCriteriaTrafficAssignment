# Bicriteria Traffic Assignment

Jacob M. Aguirre, Anton J. Kleywegt, and Renato D. C. Monteiro

Submitted to *Operations Research*. [arXiv:2611.32682](https://arxiv.org/abs/2611.32682)

## Numerical results

The computational experiments compare Algorithm BTA with the methods of
Daganzo, Dial, Marcotte–Zhu, and Xie et al. (SBA) for smooth instances
and with the method of Dafermos for nonsmooth instances.

| Instances | Distribution of $w$ | Solver | Tolerance $\varepsilon_i$ | Instances $i$ solved by BTA in time $T_i$ |
| --- | --- | --- | --- | --- |
| Smooth | Uniform on $[6,30]$ | FISTA | $10^{-5}$ | [14/17](results/smooth/bta.csv) |
| Nonsmooth | Equal point masses at $0, 2.5, 5, 7.5, 10$ | Ad-GPB | $10^{-3}$ | [15/17](results/nonsmooth/bta.csv) |

For instance $i$, the solution time $t_{i,\mathrm{BTA}}$ is the first time $t$
at which the relative gap satisfies $\gamma_{i,\mathrm{BTA}}(t) \leq \varepsilon_i$,
capped at the maximum compute time $T_i$.

We used $T_i = 3600$ seconds for all instances except Goldcoast, Chicago Regional,
and Philadelphia, for which we used $21600$ seconds for smooth instances and
$86400$ seconds for nonsmooth instances.

[Tables 1 and 2](https://arxiv.org/pdf/2611.32682#page=29) compare the methods.
[Table 3](https://arxiv.org/pdf/2611.32682#page=30) reports the solution times
and final gaps for BTA.

## Computational experiments

| Path | Contents |
| --- | --- |
| [data/](data/) | Network data, travel demands, and tolls for the 17 benchmark networks |
| [configs/bta.json](configs/bta.json) | Parameter settings for BTA |
| [results/smooth/](results/smooth/) | Solution times and relative gaps for BTA on smooth instances |
| [results/nonsmooth/](results/nonsmooth/) | Solution times and relative gaps for BTA on nonsmooth instances |

## [Linux x86-64 binaries](binaries/linux-x86_64)

| Benchmark networks | Smooth instances | Nonsmooth instances |
| --- | --- | --- |
| Braess | [BTA_smooth_Braess](binaries/linux-x86_64/BTA_smooth_Braess) | [BTA_nonsmooth_Braess](binaries/linux-x86_64/BTA_nonsmooth_Braess) |
| Goldcoast, Chicago Regional, and Philadelphia | [BTA_smooth_large](binaries/linux-x86_64/BTA_smooth_large) | [BTA_nonsmooth](binaries/linux-x86_64/BTA_nonsmooth) |
| All other networks | [BTA_smooth](binaries/linux-x86_64/BTA_smooth) | [BTA_nonsmooth](binaries/linux-x86_64/BTA_nonsmooth) |

**Smooth instances** · [Daganzo](binaries/linux-x86_64/Daganzo) · [Dial](binaries/linux-x86_64/Dial) · [Marcotte–Zhu](binaries/linux-x86_64/MZ) · [SBA](binaries/linux-x86_64/SBA)

**Nonsmooth instances** · [Dafermos](binaries/linux-x86_64/Dafermos)

### Sioux Falls

From the repository root, run both instances in Bash on Linux x86-64.

```bash
sf=data/SiouxFalls
common=(--network="$sf/net.csv" --trips="$sf/trips.csv" --tolls-csv="$sf/tolls.csv"
        --threads=24 --master-threads=1 --timeout=1 --max-inner=2147483647
        --strict-restart --full-gap-stop --gap-stop --scaled-backtrack --no-report)

# Smooth instance (FISTA)
BTA_PRICING=bpsp ./binaries/linux-x86_64/BTA_smooth "${common[@]}" \
  --mode=smooth --dist=uniform --wmin=6 --wmax=30 --initialization=mz-free-flow \
  --rpf-tol=1e-7 --relative-subproblem-tol=0.1 --gap-check-every=5 --relax-after=5

# Nonsmooth instance (Ad-GPB)
BTA_PRICING=bpsp ./binaries/linux-x86_64/BTA_nonsmooth "${common[@]}" \
  --mode=nonsmooth --dist=staircase --wmin=0 --wmax=10 \
  --stair-w='0|2.5|5|7.5|10' --stair-p='0.2|0.4|0.6|0.8|1' \
  --bundle-method=adgpb --adgpb-tau=0.5 --bundle-prox-step=0.001 --rpf-tol=3.5e-5
```

## Network data

The network inputs are derived from
[Transportation Networks for Research](https://github.com/bstabler/TransportationNetworks#license)
and are for academic research only. Decompress the `.xz` demand files before use.

## References

### Comparison methods

- **Dafermos.** Dafermos SC (1972). [The Traffic Assignment Problem for Multiclass-User Transportation Networks](https://doi.org/10.1287/trsc.6.1.73). *Transportation Science*, 6(1), 73–87.
- **Daganzo.** Daganzo CF (1983). [Stochastic Network Equilibrium with Multiple Vehicle Types and Asymmetric, Indefinite Link Cost Jacobians](https://doi.org/10.1287/trsc.17.3.282). *Transportation Science*, 17(3), 282–300.
- **Dial.** Dial RB (1996). [Bicriterion Traffic Assignment: Basic Theory and Elementary Algorithms](https://doi.org/10.1287/trsc.30.2.93). *Transportation Science*, 30(2), 93–111.
- **Marcotte–Zhu.** Marcotte P, Zhu DL (1997). Equilibria with Infinitely Many Differentiated Classes of Customers. *Complementarity and Variational Problems: State of the Art*, SIAM, 234–258.
- **SBA.** Xie J, Wang Q, Li J, Nie Y (2026). [An Efficient Algorithm for Continuous Bi-Criteria Traffic Assignment](https://doi.org/10.1287/opre.2024.0761). *Operations Research*, 74(5), 2415–2437.

### Subproblem solvers

- **FISTA.** Sujanani A, Monteiro RDC (2024). [Efficient Parameter-Free Restarted Accelerated Gradient Methods for Convex and Strongly Convex Optimization](https://arxiv.org/abs/2410.04248).
- **Ad-GPB.** Monteiro RDC, Zhang H (2024). [Parameter-Free Proximal Bundle Methods with Adaptive Stepsizes for Hybrid Convex Composite Optimization Problems](https://arxiv.org/abs/2410.20751).
