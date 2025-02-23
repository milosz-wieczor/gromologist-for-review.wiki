
### Problem:

You created your system, perhaps using a complex and time-consuming workflow, but noticed a missing disulfide bridge or covalent ion (e.g. zinc) coordination bond. Or, you want to cleave your protein chain to see the effects of proteolysis on your system of interest.

### Solution workflow:

1. Load the topology + structure and identify the sites where the modification should be introduced.
2. Choose the modification and introduce it with a Gromologist tool of choice:

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

1. Load the trajectory together with a compatible structure:

```python
t = gml.Top('topol.top', pdb='system.pdb')
```

2. Let's assume you want to add an intra-chain disulfide between residues 3 and 48 (note that you will be prompted for an `.rtp` file that contains the disulfide's definition - that's how Gromologist knows what charges and atom types to use):

```
mol = t.get_molecule('Protein_chain_A')
mol.add_disulfide(3, 48)
```

Similarly, to create an inter-chain disulfide between residue 3 of chain A and residue 48 of chain B, one could use:

```
mol.add_disulfide(3, 48, other=t.get_molecule('Protein_chain_B'))
```

To add ion coordination between Cys or His and Zn or Fe, use:

```
mol.add_coordinated_ion(154, 1, other=t.get_molecule('Zn_ion'))
```

And to introduce a protein cleavage site, go for:

```
mol.cleave_protein(after_residue=67)
```

Again, in each case you will be prompted for an .rtp file to read the properties of terminal or deprotonated/oxidized residues. If a structure file is provided with the topology, you can save both after editing:

```
t.save_top('edited.top')
t.pdb.save_pdb('edited.pdb')
```