### Problem:

You made some changes to your workflow, force field, or scripts, and wonder if they have any undesired effects on the energetics of your system. Or perhaps you created two systems through different means and need to see if, say, only specific components of the system have different energies. This is tedious to do by hand, so Gromologist has a quick solution for you.

NOTE: This tool provides energies as calculated by Gromacs, using a standard Coulomb cut-off of 1.2 nm and several other basic parameter choices, listed in `gml.gen_mdp()` . Mind that the results might differ between different versions of Gromacs if errors were corrected (or introduced) in the meantime.

### Solution workflow:

**Pathway 1**:

1. Prepare the two topologies that you want to compare, and a structure that's compatible with both.
2. Do the calculation on the whole system, and (optionally) identify the subsystem or pair of subsystems that is causing the difference.

**Pathway 2**:

1. Prepare the two topologies to be compared (no structure).
2. Compare the parameter sets directly with `Top.compare_two_ffparamsets()`.

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

**Pathway 1**:

1. Let's assume you have the topologies to compare and the compatible structure named as follows:

```bash
> ls
topol_old.top  topol_new.top  conf.gro
```

2. Start with the basic setup:

```python
gml.compare_topologies_by_energy('conf.gro', 'topol_old.top', 'topol_new.top')
```

If your topologies are equivalent, you will give an answer like:

```python
Topology 1 has energy [-1673.04834], topology 2 has energy [-1673.04834]
```

Otherwise, you will see the breakdown of mismatched terms:

```python
Topology 1 has energy [-1673.04834], topology 2 has energy [-1673.352783]
Found inconsistencies in terms:
  proper-dih.: val1 = [389.461578], val2 = [389.460754]
  potential: val1 = [-1673.04834], val2 = [-1673.352783]
  angle: val1 = [128.865784], val2 = [128.56218]
The respective differences are::
  proper-dih.: diff = [-0.0008239999999659631]
  potential: diff = [-0.304442999999992]
  angle: diff = [-0.30360399999997867]
```

If you want to see which part of the system is responsible for the difference, you can try bisection (this system has 3 residues):

```python
gml.compare_topologies_by_energy(f'conf.gro', f'new_explicit.top', f'wrong.top', group_a='resid 1 2')
Topology 1 has energy [-611.441589], topology 2 has energy [-611.441589]
```

```python
gml.compare_topologies_by_energy(f'conf.gro', f'new_explicit.top', f'wrong.top', group_a='resid 3')
Topology 1 has energy [-595.347534], topology 2 has energy [-595.347534]
```

```python
gml.compare_topologies_by_energy(f'conf.gro', f'new_explicit.top', f'wrong.top', group_a='resid 4')
Topology 1 has energy [-233.667511], topology 2 has energy [-233.97197]
Found inconsistencies in terms:
  proper-dih.: val1 = [81.054298], val2 = [81.053452]
  potential: val1 = [-233.667511], val2 = [-233.97197]
  angle: val1 = [32.097198], val2 = [31.793594]
The respective differences are::
  proper-dih.: diff = [-0.0008460000000098944]
  potential: diff = [-0.3044590000000085]
  angle: diff = [-0.303604]
```

Bingo! The discrepancy is in residue 4. Now it should be much easier to identify.

You can also look for differences in pairwise energies using two group definitions:

```python
gml.compare_topologies_by_energy(f'conf.gro', f'new_explicit.top', f'wrong.top', group_a='protein', group_b='nucleic')
```

For cases where two topologies differ by a constant energy offset (e.g. different dihedral definition), you can provide a trajectory to ensure that the difference is constant within numerical precision:

```
gml.compare_topologies_by_energy(f'conf.gro', f'new_explicit.top', f'wrong.top', traj='equil.xtc')
```

And if you're getting errors, switch the `quiet` parameter to `False` to see output from Gromacs commands:

```
gml.compare_topologies_by_energy(f'conf.gro', f'new_explicit.top', f'wrong.top', quiet=False)
```

**Pathway 2**:

1. Read the first topology:

```
t = gml.Top('ff_ver1/merged_topology.top')
```

2. Run the comparison against another topology:

```
t.compare_two_ffparamsets('ff_ver2/merged_topology.top')

Comparing ff parameters:
Unmatched parameters in topology ff_ver1/merged_topology.top:
      H4       OC   1   0.2733769348800000   0.2112816433105347   
      H9       OC   1   0.2689225706755000   0.2112816433105347   
Unmatched parameters in topology ff_ver2/merged_topology.top:
      H4       OC   1   0.2833769348800000   0.2112816433105347
      H9       OC   1   0.2789225706755000   0.2112816433105347
```