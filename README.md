# GBM and CIR Simulations

Monte Carlo simulations of two processes that are widely used in finance, with 10,000 paths each.

## Geometric Brownian motion

The standard model for stock prices, simulated with its exact solution.

```math
dS_t = \mu S_t \, dt + \sigma S_t \, dW_t
```

![GBM paths](figures/gbm_paths.png)

## Cox-Ingersoll-Ross process

A mean-reverting model often used for interest rates, simulated with the Euler-Maruyama method.

```math
dr_t = \kappa (\theta - r_t) \, dt + \sigma \sqrt{r_t} \, dW_t
```

![CIR paths](figures/cir_paths.png)

The notebook also checks the Feller condition, which decides whether the exact process can reach zero.

## Notes

- No random seed is set, so each run gives different paths.
- The Euler-Maruyama method is approximate, and negative values are set to zero.

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```
