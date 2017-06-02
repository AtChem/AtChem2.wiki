The parameters controlling the solver are input from `modelConfiguration/solver.parameters`. See [Model parameters](https://github.com/AtChem/AtChem/wiki/Model-parameters) for the parameters that define the solver behaviour.
The solver parameters are:

- **atol**: absolute tolerance (positive real) value for the solver (a fuller explanation of this value and **rtol** can be found in the CVODE guide)
- **rtol**: relative tolerance (positive real) value for the solver
- **Jv approximation**: a boolean (1 = Yes, 0 = No) as to whether to use a user-supplied calculation of the Jacobian to calculate Jv for a given vector v. This is only allowed in the case where **solver type** (see below) is set to 1 or 2. In this case, a call to `FCVSPILSSETJAC()` is made, which tells the solver to use the approximation as defined by the function `FCVJTIMES()`. However, currently this feature is never used because we never need to calculate Jv: no preconditioner that relies upon this value is currently used, so this is a bit of a dead-end currently.
- **Delta Jv**: This (positive real) value should probably be used in `FCVJTIMES()` instead of the hard-coded `delta` in place there currently. This sets the width of the interval over which the approximate derivative is calculated.
- **Delta main**: (positive real) is the linear convergence tolerance factor of the GMRES linear solver.
- **Lookback** (positive integer) is the maximum Krylov subspace dimension of the GMRES linear solver.
- **Maximum solver step size** (positive real) is the maximum size of the timesteps that the solver is allowed to use
- **Maximum number of steps in solver** (positive integer) limits the number of steps used before reaching *tout*, the next output time.
- **Solver type** (integer in the range 1, 2, 3): Selects the linear solver to use - 1 for GMRES, 2 for GMRES preconditioned with a banded preconditioner, 3 for a dense solver.
- **Banded Preconditioner Upper Bandwidth**: (integer) used in the case that **Solver type**=2
- **Banded Preconditioner Lower Bandwidth**: (integer) used in the case that **Solver type**=2
