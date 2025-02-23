### Problem:
You wish to create an alchemical within an existing topology. The other residue exists in the `.rtp` database (possibly of a separate force field version) so the types, charges and parameters can be easily transferred, but it's a lot of otherwise manual work. As an example, we can convert a DNA residue (thymine) to an RNA residue (uracil).

IMPORTANT: This protocol (as of now) is not suitable for `.rtp` entries produced with [this tutorial](System-with-externally-parametrized-residue), or in general `.rtp` entries that define additional FF parameters. For now, it is assumed that all parameters can be assigned from `[ atomtypes ]`, `[ bondtypes ]`, `[ angletypes ]` etc.

NOTE: This just produces an alchemical **topology**. To generate a compatible structure, you might need to check the location of the new dummy atoms, and add corresponding atoms in the `.pdb`/`.gro` with modified coordinates. Usually, a round of energy minimization will fix the resulting structural distortions, but be careful.

### Solution workflow:
1. Identify the `.rtp` entry and make a dictionary of atom names corresponding to each other in both states.
2. Use Gromologist to create the alchemical residue.
3. Add FF parameters from the current or another FF directory.
4. Add missing atom types, if necessary, and save.

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

1. Let's identify atoms that convert into one another:
```python
matches = {'C7': 'H5', "H2'2": "O2'", "O1P": "OP1", "O2P": "OP2"}
```

2. Now we can run the function that will convert residue 4 of the first molecule (DT) into U according to a chosen `.rtp` file:
```python
t = gml.Top('topol.top')
t.molecules[0].alchemize(4, 'U', rtp='/usr/share/gromacs/top/amber12sb.ff/rna.rtp', matching_atoms=matches)
```

3. Add parameters to state B from an external FF file:

```python
ext_t = Top('/usr/share/gromacs/top/amber12sb.ff/forcefield.itp')
t.add_ff_params(external_paramsB=ext_t.parameters)
```

Note that if your source and target residue come from the same FF, you can just run `t.add_ff_params()` instead; the above is a more general version.

4. Add new atomtypes, if state B is created with a different FF, and save the result:

```python
t.add_parameters_from_file('/usr/share/gromacs/top/amber12sb.ff/forcefield.itp', sections='atomtypes')
t.save_top('alchemical.top')
```

At the end, it's advised to run `t.find_missing_ff_params()` to make sure parameter assignment was successful.