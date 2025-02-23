
### Problem:

You want to perform an equilibrium alchemical calculation to calculate relative free energies through, for example, [thermodynamic integration](https://www.alchemistry.org/wiki/Thermodynamic_Integration). You know that the choice of intermediate lambda is important for convergence, but you don't know how to optimize the lambda-spacing.

### Solution workflow:

1. Obtain the alchemical topology/structure (e.g. with the [PMX](http://pmx.mpibpc.mpg.de/) webserver)
2. Prepare input files according to your selected method.
3. Run the `gml.ConvergeLambdas` module

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

1. This step is external and specific to your research question, but the [PMX](http://pmx.mpibpc.mpg.de/) webserver will provide you with standard alchemical topologies for protein/nucleic acids mutations.
2. It is advantageous to start your simulations from equilibrium simulations in both alchemical states - to do this, prepare two `.xtc` files corresponding to such simulations (featuring the alchemical atoms/dummies; note, this requires `mdtraj` to be installed). Otherwise, you can start with a simple `.gro` file, or two .gro files, one for state A and one for state B.
3. Once you have all these file, you can run `gml.ConvergeLambdas` on a cluster (ideally through a script, using multiple CPUs):

```python
cl = gml.ConvergeLambdas('topol.top', 'minimized.gro', njobs=12, mpiexec='mpiexec') # the easiest version
cl.run()
```

This will iteratively run series of 12 parallel simulations in lambda-states that are initially equidistant, and will adjust the spacing between neighboring lambda-windows to equalize replica exchange probabilities between them. Initially the simulations are short, and get progressively longer to increase numerical stability when approaching convergence. The evolution of lambda-values will be written to a log file. Also, `mpiexec` will be used to run `gmx_mpi`.

To start from an existing guess, one can provide an `initguess=lambda-vals.dat` parameter in the `ConvergeLambda` constructor.

**Note**: The total number of simulations (`njobs`) has to be a multiple of the number of CPUs, as this command repeatedly calls `gmx mdrun_mpi` with `multidir` under the hood.