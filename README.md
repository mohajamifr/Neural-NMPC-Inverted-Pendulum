# Inverted Pendulum Swing-Up with Neural Nonlinear MPC

How can a cart swing a hanging pendulum upright and keep it balanced when the only control input is a horizontal force on the cart?

This simulation uses nonlinear model predictive control (NMPC) with a neural network that predicts the cart and pendulum’s motion. The controller handles both swing-up and balancing and aims to return the cart to the center of the track.

| [Single pendulum](cp_nnmpc.ipynb) |
| --- |
| ![Cart swinging the pendulum upright](animations/cp_nnmpc.gif) |

## How it works

The notebook trains a neural network on simulated motion. The network learns to predict how much the cart’s velocity and the pendulum’s angular velocity change over 0.01 seconds.

The notebook uses **physics-aware feature engineering** to represent the pendulum angle with sin(θ) and cos(θ), so angles a full turn apart have the same representation. It also includes F cos(θ) to capture how the effect of the cart force F depends on the pendulum angle.

After training, the notebook corrects the **output layer bias** to preserve the upright equilibrium. When the pendulum is upright, both the cart and pendulum are at rest, and no force is applied, the network predicts zero change in both velocities.

Every 0.05 seconds, the controller uses the network to predict the next 2 seconds of motion. It chooses a sequence of forces that raises the pendulum while penalizing cart displacement and control effort. The optimization limits force to ±3 N and predicted cart position to ±0.25 m.

The controller applies only the first force in the optimal sequence to the cart for 0.05 seconds. It then solves the optimization problem again using the updated state. The notebook plots the motion and control force and displays an interactive animation.

## Run the simulation

From the repository folder, install the Python dependencies and start JupyterLab.

```bash
python -m pip install jupyterlab ipykernel numpy casadi matplotlib tqdm torch pillow
python -m jupyterlab
```

Open `cp_nnmpc.ipynb` and select **Run → Run All Cells**. The first run trains the network and saves its weights to `cp_nnmpc_weights.pt`. Subsequent runs reuse the saved weights.
