# FNOA: Fishnet Optimization Algorithm

MATLAB code for the Fishnet Optimization Algorithm (FNOA), a physics-based metaheuristic for continuous single-objective optimization, together with the scripts and result files behind the paper:

> S. O. Ekwe, S. O. Oladejo, S. Mirjalili, "Fishnet optimization algorithm: A physics-based metaheuristic inspired by the hydrodynamics of flexible nets in oscillatory flow," submitted to *Knowledge-Based Systems*, 2026.

Release **v1.0.0** is the version used for every result in the paper. All runs were made in **MATLAB R2023a**.

## How FNOA works

Each candidate solution is a knot of a fishing net in waves. In every wave cycle, each knot moves under the Morison load that the water exerts on it:

- a **current** pulls the knot toward a knot of the *catch zone*, the group of best knots;
- a **wave term** built from two other knots moves it along the net;
- the **added mass** of the entrained water damps its previous step;
- the **lift** of the net pushes it across the relative flow.

As the mesh of the net closes during the run, the catch zone narrows and the lift grows, so one physical schedule moves the search from exploration to exploitation. Each knot also learns its own wave gain and twine coupling from its successful moves, so the search adapts to the problem without tuning. A knot that stalls while the whole net has stalled is recast and drifts before it rejoins the catch zone.

Each knot uses exactly one objective evaluation per cycle, so a run with `nPop` knots and `MaxIt` cycles uses `nPop*(MaxIt+1)` evaluations.

## Quick start

```matlab
% Minimize the 30-dimensional sphere function
fobj = @(x) sum(x.^2);
nVar = 30;  LB = -100;  UB = 100;
nPop = 30;  MaxIt = 500;

[best_Iter, best_Cost, best_Position] = FNOA(fobj, LB, UB, nVar, nPop, MaxIt);

semilogy(best_Iter); xlabel('Cycle'); ylabel('Best objective value');
```

**Inputs:** objective function handle, lower and upper bounds (scalars or `1 x nVar` vectors), number of variables, number of knots, number of cycles.

**Outputs:** best value after each cycle (`MaxIt x 1`), best objective value, best position.

The user sets only the number of knots and the number of cycles. The other constants are fixed inside `FNOA.m`:

| Constant | Value | Origin |
|---|---|---|
| Twine diameter `D` | 0.175 cm | Physical: net model of Tang et al. (2020) |
| Half-mesh size `lam0 -> lam1` | 2.0 -> 0.5 cm | Physical: Tang et al. (2020) |
| Added-mass coefficient `KM` | 1 | Physical: C_M = 2 in Tang et al. (2020) |
| Lift coefficient `C_L` | Løland's formula | Physical: Løland (1991) |
| Catch-zone fraction `p0 -> p1` | 0.7 -> 0.1 | Design |
| Redraw probability | 0.1 | Design |
| Recast threshold `L` | 80 cycles | Design |
| Drift length `S` | 25 cycles | Design |

## Repository layout

```
FNOA/
├── FNOA.m                 % the algorithm
├── Make_Shifted.m         % shifted and shifted-rotated versions of F1-F13
├── Run_RecastStudy.m      % study of the recast threshold L
├── Run_NetSnapshots.m     % runs of the net on CEC2022 landscapes
├── Fig_Dynamics.m         % moving parts of FNOA during a run
├── results/               % .mat files of all runs used in the paper
├── LICENSE
└── README.md
```

## Reproducing the paper

The `results/` folder holds the outputs of 30 independent runs of each algorithm on each problem:

| Files | Content |
|---|---|
| `res_standard.mat`, `res_shift.mat`, `res_rot.mat` | Classical, shifted, and shifted and rotated functions (d = 30) |
| `res_cec2022_D10.mat`, `res_cec2022_D20.mat` | CEC2022 benchmark at d = 10 and d = 20 |
| `res_scal_shift.mat` | Shifted functions at d = 50, 100, 500, and 1000 |
| `res_eng.mat`, `objviol_eng.mat` | Eleven engineering problems, objective and constraint violation |
| `mech_shift.mat`, `mech_rot.mat` | FNOA with each mechanism switched off |
| `recast_*.mat` | Study of the recast threshold L |
| `sens_shift.mat`, `sens_rot.mat` | Sensitivity to the constants of FNOA |
| `time_*.mat` | Run times |
| `net_snapshots.mat` | Positions of the net on CEC2022 landscapes |

Every algorithm in the comparison is stopped at exactly the same number of objective evaluations: 15,030 on the classical, shifted, rotated, and engineering problems, and 200,000 and 1,000,000 on CEC2022 with d = 10 and d = 20.

The CEC2022 functions need the official shift vectors, rotation matrices, and shuffle data of the competition (Kumar et al., 2021), which are not redistributed here. Place them in an `input_data/` folder on the MATLAB path before running the CEC2022 scripts. The Wilcoxon rank-sum and Friedman tests use the Statistics and Machine Learning Toolbox.

## Citation

If you use FNOA, please cite the paper:

```bibtex
@article{ekwe2026fnoa,
  title   = {Fishnet optimization algorithm: A physics-based metaheuristic inspired by the hydrodynamics of flexible nets in oscillatory flow},
  author  = {Ekwe, Stephen O. and Oladejo, Sunday O. and Mirjalili, Seyedali},
  journal = {Knowledge-Based Systems},
  note    = {Submitted},
  year    = {2026}
}
```

## License

This code is released under the MIT License. See `LICENSE`.

## Contact

Stephen O. Ekwe, Cape Peninsula University of Technology, Cape Town, South Africa: ekwes@cput.ac.za
