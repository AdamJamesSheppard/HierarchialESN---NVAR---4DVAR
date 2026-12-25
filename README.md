# Hierarchical echo state networks, NVAR and 4D-Var

This repository contains the historical exported notebook archive and its PDF. The files are preserved as research evidence; the results should be read as exploratory.

Three related questions need to be kept distinct. An echo state network computes recurrent features $r_{k+1}=\tanh(Wr_k+W_{in}u_k)$ and fits a linear readout. Nonlinear vector autoregression builds explicit delayed-state polynomial features and fits a readout, commonly using regularised least squares. Four-dimensional variational assimilation, on the other hand, estimates a state using a background term and observation misfits over a time window. In the strong constraint formulation,

$$J(x_0)=\tfrac12\|x_0-x_b\|_{B^{-1}}^2+\tfrac12\sum_k\|y_k-H_k M_{0\to k}(x_0)\|_{R_k^{-1}}^2.$$

The underlying evolution map $M_{0\to k}$ must be specified; the objective alone cannot establish good assimilation. Comparisons must use matching time indices, a fixed observation model, and a consistent evaluation window.

See the related [Lorenz learning repository](https://github.com/AdamJamesSheppard/Echo-State-Networks-Nonlinear-Vector-Autoregression-and-Data-Assimilation-for-Chaotic-Systems) for an auditable forward-forecast baseline. The archived files have not been rerun or scientifically validated in this documentation update.
[Gauthier et al. (2021), Next generation reservoir computing](https://doi.org/10.1038/s41467-021-25801-2).

## Mathematical textbook introduction

[Read the mathematical introduction (PDF)](docs/Textbook-Introduction.pdf) · [LaTeX source](docs/Textbook-Introduction.tex).

The companion develops the mathematical foundations, worked examples, figures, implementation changes and limitations.
