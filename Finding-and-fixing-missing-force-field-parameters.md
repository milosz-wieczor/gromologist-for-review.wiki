### Problem:

Your system includes minor modifications (linkers, atom substitution etc.) that are of little relevance to the main objective of your simulation, i.e., do not require a thorough parametrization against QM data. \`gmx grompp\` complains about the missing parameters, though, and you need a quick solution to fill them in based on analogy.

### Solution workflow:

1. Load the topology and identify the missing parameters.
2. Choose a method for fixing the parameters, depending on the issue.

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

Let's use a topology that contains selenomethionine as an example.

1. Find the parameters that are missing:

```python
t = gml.Top('topol.top')
t.find_missing_ff_params()
```

This will go through individual sections, matching entries to their FF parameters. The result will be the following:

```python
Couldn't find definition of atom type SE (atom 948 in molecule Protein_chain_A) in parameters 
Searching in molecule Protein_chain_A, section bonds-1... 
Couldn't find params for interaction type bonds 1, atom types ('CT', 'SE'), atom numbers (945, 948) 
Couldn't find params for interaction type bonds 1, atom types ('SE', 'CT'), atom numbers (948, 949) 
Searching in molecule Protein_chain_A, section angles-1... 
Couldn't find params for interaction type angles 1, atom types ('CT', 'CT', 'SE'), atom numbers (942, 945, 948) 
Couldn't find params for interaction type angles 1, atom types ('H1', 'CT', 'SE'), atom numbers (946, 945, 948) 
Couldn't find params for interaction type angles 1, atom types ('H1', 'CT', 'SE'), atom numbers (947, 945, 948) 
Couldn't find params for interaction type angles 1, atom types ('CT', 'SE', 'CT'), atom numbers (945, 948, 949) 
Couldn't find params for interaction type angles 1, atom types ('SE', 'CT', 'H1'), atom numbers (948, 949, 950) 
Couldn't find params for interaction type angles 1, atom types ('SE', 'CT', 'H1'), atom numbers (948, 949, 951) 
Couldn't find params for interaction type angles 1, atom types ('SE', 'CT', 'H1'), atom numbers (948, 949, 952) 
Searching in molecule Protein_chain_A, section dihedrals-1... 
Couldn't find params for interaction type dihedrals 9, atom types ('CT', 'CT', 'SE', 'CT'), atom numbers (942, 945, 948, 949) 
Couldn't find params for interaction type dihedrals 9, atom types ('H1', 'CT', 'SE', 'CT'), atom numbers (946, 945, 948, 949) 
Couldn't find params for interaction type dihedrals 9, atom types ('H1', 'CT', 'SE', 'CT'), atom numbers (947, 945, 948, 949) 
Couldn't find params for interaction type dihedrals 9, atom types ('CT', 'SE', 'CT', 'H1'), atom numbers (945, 948, 949, 950) 
Couldn't find params for interaction type dihedrals 9, atom types ('CT', 'SE', 'CT', 'H1'), atom numbers (945, 948, 949, 951) 
Couldn't find params for interaction type dihedrals 9, atom types ('CT', 'SE', 'CT', 'H1'), atom numbers (945, 948, 949, 952)
```

2. Add parameters by analogy, assuming that all entries for type `SE` can be taken from corresponding entries for type `S`:

```python
t.find_missing_ff_params(fix_by_analogy={"SE": "S"})
```

If needed, edit the new atomtype (values just for demonstration):

```python
t.parameters.edit_atomtype(atomtype="SE", new_sigma=0.38754, new_epsilon=2.6066):
```

3. Check again, to make sure that the missing parameters have been assigned:

```python
Searching in molecule Protein_chain_A, section bonds-1... 
Searching in molecule Protein_chain_A, section angles-1... 
Searching in molecule Protein_chain_A, section dihedrals-1... 
```

##### Optional: fixing alchemical topologies

Here for the sake of example, S is alchemically changed to SE

1. Find the missing parameters:

```bash
t = gml.Top('topol.top')
t.find_missing_ff_params()
```

2. Fix the parameters for state B using parameters for state A with:

```
t.find_missing_ff_params(fix_B_from_A=True)
```

Depending on your setup, you might need to use `fix_A_from_B=True`, or `fix_dummy=True` if all you need is to set the parameters involving dummy atoms (i.e., types that start with `D`) to 0.