### Problem:
You want to calculate energies, possibly between two subsets, along a trajectory (or for a single frame). It's quite cumbersome to do it manually, as one has to prepare an `.mdp` file, launch `gmx grompp`, `gmx mdrun`, `gmx energy`, and then choose the desired terms.

### Solution workflow:
1. Prepare your files: structure, topology, and (optionally) trajectory.
2. Make sure your selection strings yield correct subsystems.
3. Use Gromologist to calculate the energies.

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

1. Let's assume we have:
```bash
ls
dyn.xtc  merged_topology.top  box.pdb
```

2. We want to calculate the total energy between residue 33 of chain A and residue 5 of chain C:

```python
p = gml.Pdb('box.pdb')
p.get_atoms('resid 33 and chain A')
p.get_atoms('resid 5 and chain C')
# check if the printed atoms are correct
```

3. Now let's calculate the interaction energy:

NOTE: By default, a cutoff of 2.0 nm is applied to nonbonded interactions (changed in v0.33). To specify the cutoff, set e.g. `nb_cutoff=2.5` - it has to be smaller than half of the shortest box vectors though!

```python
ener = gml.calc_gmx_energy(struct='box.pdb', topfile = 'merged_topology.top', quiet = True, \
  traj='dyn.xtc', group_a = 'resid 33 and chain A', group_b = 'resid 5 and chain C')
ener.keys()
dict_keys(['coul-sr:g1-g2', 'lj-sr:g1-g2', 'sum'])
```

If all worked correctly, you will get a dictionary containing three lists, one for short-range Coulombic interaction between the two groups, one for the corresponding LJ interaction, and one for the sum of both. If you want these to be saved to an external file, add `savetxt='energies.dat'` to the parameters of `gml.calc_gmx_energy`.

If, on the contrary, you got an error message along the lines of `ValueError: '1' is not in list`, switch to `quiet=False` and look through Gromacs outputs to identify the issue - it can be an issue with naming, atom count, paths, missing parameters etc, usually reported by `gmx grompp`.

You can also easily get access to all the dynamic parameters reported by `gmx energy` by setting `terms=all`:

```python
ener = gml.calc_gmx_energy(struct='box.pdb', topfile = 'merged_topology.top', quiet = True, \
  traj='dyn.xtc', terms='all')
ener.keys()
dict_keys(['bond', 'angle', 'proper-dih.', 'improper-dih.', 'lj-14', 'coulomb-14', 'lj-(sr)', \
  'coulomb-(sr)', 'potential', 'box-x', 'box-y', 'box-z', 'volume', 'density'])
```

This way we can quickly plot e.g. the density, dihedral energy, total potential energy etc. simply by accessing the lists associated with each key:

```python
ener['volume']
[1526.603516, 1527.061401, ..., 1528.235229, 1528.827881]
```