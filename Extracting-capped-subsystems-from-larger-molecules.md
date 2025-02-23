### Problem:

You have a larger molecular system, and want to study its sub-component to simplify the problem or remove the effect of a specific moiety that is covalently linked (for example, a central base pair from a DNA molecule, or the capped triphosphate from ATP). However, parameterizing it from scratch is complicated, and you're happy with a simple methyl cap at the cleavage site.

### Solution workflow:

1. Extract the specific subsystem from the topology/structure, keeping heavy atoms that will become hydrogens.
2. Identify a selection for all heavy atoms that should be converted to hydrogens.
3. Run the conversion function.
4. Save and verify that your structure/topology contain the correct modifications.

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

1. Assume we're converting a nucleoside to a methylated nucleobase (keeping `C2'` and `O4'`):

```python
t = gml.Top('nside.top', pdb = 'nside.pdb')
t2 = t.from_selection("resid 1 and name C1' H1' C2' O4' N9 C8 H8 N7 C5 C6 O6 N1 H1 C2 N2 H21 H22 N3 C4")
```

2-3. We want to convert all atoms named C2' and O4' to hydrogens:

```python
mol = t2.molecules[0]
# here we declare that we want to redistribute excess charge on hydrogens 
# so that the molecule ends up neutral:
mol.convert_to_hydrogens("name C2' O4'", neutralize_h=True, target_mol_charge=0)
# checking the result:
mol.list_atoms()
```

4. Save both the topology and structure:

```python
t2.save_top('nbase.top')
t2.pdb.save_pdb('nbase.pdb')
```

Now, watch `nbase.pdb` in VMD or Pymol, and make sure your topology in `nbase.top` has correct names. You can also run `t2.find_missing_ff_params()` to make sure there are no missing parameters. 

NOTE: Some force fields (such as CHARMM) might have separate atom types for methine/methylene/methyl hydrogens; in this protocol, we're just copying atom types from the existing hydrogen, as well as simplifying charge assignment to a simple redistribution. The best option is to place your caps far from the region of interest, but if that's not an option, you might want to pay extra attention to the selection of these parameters (hydrogen atom type and charge of the hydrogen/heavy atoms).