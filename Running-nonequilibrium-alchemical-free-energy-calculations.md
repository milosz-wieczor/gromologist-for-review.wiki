### Problem:

You want to perform an alchemical calculation using the non-equilibrium protocol, based on the Crooks theorem. However, it involves running up to hundreds of separate simulations as well as analyzing their output, and you don't know where to start.

**Note: the analysis module makes use of `scipy` and `sklearn` to calculate overlaps and BAR free energies, as well as `matplotlib` to visualize the results. Similarly, introducing alchemical modifications on the fly, rather than in advance, requires `pmx`. These libraries are not strictly required to prepare and run the simulations, but do install them if you want full functionality.**

### Solution workflow:

1. Prepare your alchemical topology (through a server, by hand, or [with this tutorial](Creating-an-alchemical-residue) if applicable).
2. Run equilibration for both alchemical states, at `lambda=0` and `lambda=1`, on a workstation/cluster.
3. Assemble the structure, trajectories, and the alchemical topology on a workstation/cluster.
4. Run CrooksPool and analyze the results.

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

1. Depending on the case, you might want to use the [pmx webserver](http://pmx.mpibpc.mpg.de/) for amino acid and nucleic acid mutations, [alchemize() from Gromologist](Creating-an-alchemical-residue) for cases where both states have their `.rtp` entries, or even prepare the residue manually.
2. Prepare the systems for both states. Make sure that for the purpose of equilibration, you're not using the free energy code, as it will slow down `gmx mdrun`; the easiest way to equilibrate the system in state B (`lambda=1`) is to simply swap states A and B, then drop the former state A (now B after the swap), and run it as a non-alchemical system (but keeping the dummies, as is the default here):

```python
t = gml.Top('topol.top')
t.swap_states()
t.drop_state_b()
t.save_top('topol_B_only.top')
```

Remember to use this topology **only** for the purposes of generating equilibrium trajectories, and not for the actual free energy calculation!

3. Once you have all the equilibrium trajectories, assemble the following in a separate directory:

```bash
minimized_structure.pdb
merged_topology.top
eq_traj_0.xtc
eq_traj_1.xtc
```

4. Prepare the following script (`run.py`):

```python
import gromologist as gml
p = gml.CrooksPool(struct='minimized_structure.pdb', top='merged_topology.top', xtc0='eq_traj_0.xtc', xtc1='eq_traj_1.xtc', nruns=96, init_eq=10, length=50, tmpi=False, maxwarn=2, mini=True)
p.run()
p.analyze()
p.plot_results()
```

This setup will:

- perform 96 short simulations in each direction, or 192 in total
- each short simulation will start with energy minimization, followed by 10 ps equilibration and 50 ps production
- threads-MPI will not be used (depends on your compilation)
- up to 2 `gmx grompp` errors will be ignored (that are caused by the setup of the simulations; increase if needed)

As an example, you can use the following SLURM settings to run the calculation:

```python
#SBATCH -N 1
#SBATCH -n 48
#SBATCH --time=01:30:00
 
module purge
module load gromacs/2023

python ./run.py
```

A few considerations:

- It is possible to run this code across multiple nodes, under the hood it's the `-multidir` option of `gmx mdrun` that is used to produce the simulations;
- Always choose the number of simulations that is a multiple of your CPU count, otherwise `-multidir` will complain;
- Make sure you're setting a sufficiently large `-maxwarn`, otherwise your runs might crash;
- In the current implementation, you need a compilation of Gromacs that has both `gmx` and `gmx_mpi` executables;
- Perform long equilibrations, as the convergence of non-equilibrium free energy calculations primarily depends on the amount of sampling present in the equilibrium trajectories, much less the length of the short non-equilibrium runs;
- Check the file `normalized_overlap_*.dat` for an estimate of the overlap between two densities; as a rule of thumb, higher values indicate better quality of the free energy estimate, and free energies corresponding to overlap lower than 0.01 might be questionable;
- `result_*dat` will contain the free energy estimate (remember to use the correct thermodynamic cycle!) estimated from the Crooks-Gaussian intersection method (CGI), calculated through kernel density estimation (KDE), or obtained using the Bennett acceptance ratio (BAR) estimator; the last is the most accurate, others are produced for reference;
- `prob_0.dat` and `prob_1.dat` contain the probability densities of work distributions.