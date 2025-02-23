### Problem:
You routinely prepare systems with the same general setups (box size margin, ion type/concentration, force field). Perhaps you have scripts that make it semi-automated, but still a few things need to be taken care of, and the final files are neither self-contained nor PBC-corrected.

### Solution workflow:
0. Prepare your input. That involves e.g. fixing missing atoms/residues, removing 5'-phosphates from nucleic acids etc.
1. Identify any non-standard element of your system preparation that might apply to your case. For reference, the standard workflow involves:
    - using the water model labeled as "recommended" in `watermodels.dat`
    - applying a box margin of 1.5 nm and a dodecahedron box geometry
    - adding as many water molecules as can be fit in a box
    - setting 0.15M concentration of KCl (typical intracellular conditions)
    - running an unconstrained minimization of the fully solvated output
2. Use Gromologist to prepare the system.
  - If anything failed, turn off the `quiet` option to trace back the error.
3. Move the resulting directory to your target machine, and run the equilibration there using provided scripts.

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

1. The options you can specify are the following:
```
ff:                the name of the force field directory (e.g. ), if not specified will be chosen interactively
water:             name of the water model, (e.g. 'tip3p'), if not specified will be chosen based on watermodels.dat
box:               default is 'dodecahedron', can also be 'cubic', 'triclinic', 'octahedron'
cation:            default is 'K'
anion:             default is 'CL'
ion_conc:          default is 0.15
maxsol:            a max number of water molecules can be specified to ensure that multiple systems are compatible
resize_box:        default is True, set to False to keep the box size of the original PDB file
box_margin:        default is 1.5, only works if resize_box = True
explicit_box_size: can be set with a list containing the lengths of box vectors [a, b, c]
topology:          if already exists, can be provided to skip gmx pdb2gmx
maxwarn:           default is 1, if warnings are benign can be changed to higher values
minimize:          set to False to avoid final minimization
**kwargs:          any extra 'key'='value' pair will add '-key value' to gmx pdb2gmx command,
 e.g. 'ignh' = '' will add the ignore-hydrogens '-ignh' flag
```

2. The typical commands might be the following:

```python
gml.prepare_system('struct.pdb')  # completely standard
gml.prepare_system('conf.gro', topology='topol.top')  # if the topology was already generated
gml.prepare_system('struct.pdb', cation='NA', ion_conc=0.1)  # slightly different ion conditions
gml.prepare_system('struct.pdb', box='triclinic', explicit_box_size=[5.1, 5.1, 12.9])  # elongated in Z
gml.prepare_system('struct.pdb', hmass='', ignh='')  # extra flags to gmx pdb2gmx
```

If any intermediate command fails and the last output doesn't explain why, switch to:

```python
gml.prepare_system('struct.pdb', quiet=False)  # will show the output of each command
```

3. Review the content of `equilibrate.sh` and append it to your submission script. You might want to change `gmx mdrun` for `srun gmx_mpi mdrun`, `mpiexec gmx_mpi mdrun` etc. for running on multiple nodes. A typical submission script with SLURM will look like:

```bash
#!/bin/bash -l
#SBATCH -J job
#SBATCH -N 2
#SBATCH --exclusive
#SBATCH --time=12:00:00
#SBATCH -p queue
 
cd $SLURM_SUBMIT_DIR

module load gromacs/2023

bash ./equilibrate.sh

gmx grompp -f my_own_dynamics.mdp -p merged_topology.top -c eq2.gro -t eq2.cpt
mpiexec gmx_mpi mdrun -noappend -deffnm dyn -cpi 

```