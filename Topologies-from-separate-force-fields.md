### Problem:
You want to combine e.g. an Amber protein and nucleic-acid force field that have their respective Gromacs implementations, but have never been merged into a single `.ff` directory. It is possible that type definitions and parameter modifications are conflicting, so it's not safe just to merge all parameters.

### Solution workflow:
1. Divide your system into components that can be individually passed through `gmx pdb2gmx`, e.g. the protein chains in one PDB file, and nucleic-acid chains in another.
2. Run `gmx pdb2gmx` sequentially on the two files, preferably in separate directories.
3. Use Gromologist to make both topologies self-contained.
4. Choose one of the generated topologies as the main one, and load the molecule(s) and type definitions from the other. Save the full topology, and check for missing parameters (there shouldn't be any).
5. Merge the structures so that they match the topology.

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

1. Splitting the structure:
```python
import os
os.mkdir('protein')
os.mkdir('rna')
p = gml.Pdb('system.pdb')
p.save_from_selection('protein', outname='protein/str.pdb')
p.save_from_selection('nucleic', outname='rna/str.pdb')
```
2. Generating topologies:
```bash
cd protein
gmx pdb2gmx -f str.pdb  # here and below choose the respective FFs
cd ../rna 
gmx pdb2gmx -f str.pdb
cd ..
```
3. Making self-contained topologies:
```python
for system in ['protein', 'rna']:
  t = gml.Top(f'{system}/topol.top')
  t.explicit_defines()
  t.add_ff_parameters()
  t.save_top(f'{system}/merged.top')
```
4. Updating the protein topology with the RNA topology:
```python
t = gml.Top('protein/merged.top')
t.add_parameters_from_file('rna/merged.top', prefix_type = 'X')
t.add_molecule_from_file('rna/merged.top', molcount = 1, prefix_type = 'X')
t.save_top('complete.top')
```

5. Merge the two structures in the correct order:
```python
p = gml.Pdb('protein/conf.gro')
p.insert_from('rna/conf.gro')
p.save_pdb('system.pdb')
```

As a result, `system.pdb` and `complete.top` will now contain the separately parametrized protein and RNA molecule. By analogy, other combinations of molecules (say, lipids and ligands) can be similarly prepared; moreover, it will also work if you already have a parametrized but not fully compatible topology of a system component.