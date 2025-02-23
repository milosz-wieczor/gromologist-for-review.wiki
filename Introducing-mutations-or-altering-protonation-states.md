### Problem:

You prepared a topology with some custom modifications - glycosylation, PTMs, disulfides, lengthy server workflows etc. - and want to introduce a tiny change, such as a few mutations or protonation changes, without going through the whole process again, as you would potentially run the risk of introducing unwanted differences.

### Solution workflow:

1. Prepare your files: structure, topology, and `.rtp` files for the desired force field, and identify the residues to be mutated.
2. Introduce the changes, one by one, to the coupled structure + topology object.
3. Check that all force field terms are assigned properly.

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

1. Let's assume we have:

```bash
ls
topol.top  box.pdb
```

and `topol.top` was made with `amber99sb-ildn.ff`. 

2. Say we want to mutate residues 13, 14 and 15 from `Protein_chain_A` to alanines:

```python
t = Top('topol.top', pdb='box.pdb')
prot = t.get_molecule('Protein_chain_A')
prot.mutate_protein_residue(13, 'A')
prot.mutate_protein_residue(14, 'A')
prot.mutate_protein_residue(15, 'A')
```

Upon choosing the first mutation, you'll be asked to choose the `.rtp` file based on which charges and types will be assigned - provide the number that corresponds (or is the closest) to your force field of choice. This choice will be remembered for subsequent mutations.

Once all mutations are introduced, save the resulting mutants:

```python
t.save_top('mutant.top')
t.save_pdb('mutant.pdb')
```

2a. Setting a different protonation state for Asp, Glu and Lys (His is not yet supported!) would be analogous, with the following naming conventions:

`D` is deprotonated Asp, `B` is protonated Asp

`E` is deprotonated Glu, `J` is protonated Glu

`K` is protonated Lys, `O` is deprotonated Lys

So to protonate Asp6, the following snippet can be used:

```python
t = Top('topol.top', pdb='box.pdb')
prot = t.get_molecule('Protein_chain_A')
prot.mutate_protein_residue(6, 'B')
```

3. To make sure things worked out well, it's worth running:

```
t.find_missing_ff_params()
```