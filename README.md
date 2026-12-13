EGW-ASGR-Reg: Entropic Gromov-Wasserstein Coherent Point Drift with Anisotropic Spectral Graph Regularization
Official reference implementation for the IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI) manuscript:

Yi-Zeng Hsieh, "Entropic Gromov-Wasserstein Coherent Point Drift with Anisotropic Spectral Graph Regularization for Partial and Non-Rigid 3D Point Cloud Registration".
Repository Structure
math_core.py: Anisotropic $k$-NN graph Laplacian construction, Gaussian RKHS Gram matrix, Unbalanced Entropic Gromov-Wasserstein Sinkhorn solver, and convex RKHS + Laplacian displacement solver.
model.py: EGWASGRModel and RigidICPBaseline classes.
train_eval.py: Runs 75-pair non-rigid 3D registration benchmarks across 3 cohorts, ablation study, hyperparameter sensitivity, outlier robustness, convergence curves, and Wilcoxon tests, saving all measured metrics to results.json and ablation.csv.
plot_results.py: Generates all 24 publication figures (fig1_teaser.png–fig9_exp6.png and res_01.png–res_15.png) directly from results.json.
Quick Start
pip install -r requirements.txt
python train_eval.py
python plot_results.py

