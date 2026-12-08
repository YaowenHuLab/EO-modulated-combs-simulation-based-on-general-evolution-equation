# GEE simulation of a strong EO–Kerr frequency comb

`GEE_StrongEO_Kerr.ipynb` simulates a pump-detuning scan in an electro-optically modulated Kerr cavity using the general evolution equation (GEE) and split-step Fourier transform (SSFT) method. It generates an intracavity power map and a selected comb spectrum.

## Requirements and use

Use Python 3 with NumPy, Matplotlib and Jupyter:

```sh
python -m pip install numpy matplotlib jupyterlab
python -m jupyterlab GEE_StrongEO_Kerr.ipynb
```

Run all notebook cells in order. No external data are required for the default simulation. The scan performs 280,001 round-trip updates with 1,024 angle samples and four SSFT substeps per trip; computation time depends on the computer. Any available Python kernel with the required packages can be used.

## Physical model

The field is sampled on the co-rotating azimuthal angle φ ∈ [−π, π). The cavity FSR is 50 GHz, giving a round-trip time T_R = 20 ps. The incident pump power is 1.5 W and the round-trip EO phase-modulation depth is β = 2.9π.

GEE retains pump injection every T_R. SSFT resolves dispersion, detuning, Kerr phase, loss and EO modulation using smaller steps δt = T_R/n, with n = 4 by default. Increasing `n_steps` refines propagation; pump injection must remain once per round trip, outside the substep loop.

This example uses the stationary-pump scheme of Supplementary Sec. 4.1 and Fig. S11d. The SI adopts rotational pumping, in which successive ring segments are pumped during the substeps.

## Settings and outputs

Edit the parameter cell to change `pump_power`, `modulation_depth`, `n_modes`, `n_steps`, the detuning scan or `selected_phase` (default: 0.97π). `plot_stride` controls storage, not integration accuracy. The random seed is fixed at 42.

Figures are saved under `eo_kerr_example_output` in the working directory:

- `evolution.png` and `evolution.svg`: intracavity power versus angle φ/π and detuning phase ΔT_R/π.
- `spectrum.png` and `spectrum.svg`: coupled-out modal power relative to incident pump power.

The spectrum excludes direct pump transmission and through-port interference. Optional `checkpoint_path` loads a compatible `.npy` field history with shape `(n_modes, n_rounds)`; dimensions are checked, but physical parameters must also match. The notebook does not save this full history automatically.

## Numerical scope

Check convergence by refining `n_steps` and `n_modes` separately. Noise accumulation changes with `n_steps`; use controlled noise or noise-free propagation from a common initial field for integration comparisons. This example illustrates the model; quantitative soliton drift, addressing probability and coexistence analyses are described in Supplementary Secs. 4.2–4.3 and 4.7.
