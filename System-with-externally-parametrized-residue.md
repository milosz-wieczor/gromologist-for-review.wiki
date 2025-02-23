### Problem:
Your system includes a simple ligand, and you want to go with a simple automated parametrization, e.g. from the [Acpype](https://www.bio2byte.be/acpype/) server. The server returns an `.itp` file for the ligand, but the protein has to be separately passed through `gmx pdb2gmx`, and the subsystems need to be connected afterwards.

### Solution workflow:

**Pathway 1 (simple)**: You have just one non-covalently bound ligand.
1. Split the receptor and the ligand into separate `.pdb` files.
2. Run `gmx pdb2gmx` on the receptor (protein/nucleic acid) subsystem.
3. Use Gromologist to include the molecule and the additional nonbonded parameters from the `.itp` file.

**Pathway 2 (general)**: You might have multiple ligands, or your ligand is covalently attached to a protein/nucleic acid residue.
1. Convert the `.itp` into an `.rtp` entry and add it to the `.rtp` file of your force field of choice (note: works best if you create a local copy of the .ff directory). This will also create a .hdb entry to add hydrogens.
2. Update `atomtypes.dat` using Gromologist. If your residue should become part of a polymer (e.g. a modified side chain), copy and edit `residuetypes.dat`, and make sure the `.rtp` file has appropriate "connectors" (e.g. `+N`, `-C`) by comparison with existing entries.
3. Run `gmx pdb2gmx` on the entire system.
4. Use Gromologist to transfer atom type definitions from the original `.itp` to the new `.top`.

Once all components are ready, follow the standard system preparation workflow, for example from [this tutorial](Automated-system-preparation).

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

##### Pathway 1 (simple)

1. Separate the system
```bash
cat system.pdb | grep -v IBU > protein.pdb
```

2. Run pdb2gmx
```bash
gmx pdb2gmx -f protein.pdb
```

3. Include the molecule and parameters from the `.itp` (adding the prefix just for safety - you can skip it if the ligand's types do not overlap with protein types):
```python
t = gml.Top('topol.top')
t.add_params_from_file('ligand.itp', prefix_type = 'Y')
t.add_molecule_from_file('ligand.itp', molcount = 1, prefix_type = 'Y')
t.save_top('complete.top')
p = gml.Pdb('conf.gro')
p.insert_from('ibu_GMX.pdb')  # the structure from the server, assuming the coordinates weren't changed
p.save_pdb('complete.pdb')
```

##### Pathway 2 (general)

1. Create a local copy of the .ff, and convert `.itp` to `.rtp`
```bash
cp -r /usr/share/gromacs/top/amber99sb-ildn.ff .
```
then add your new residue to the force field's `.rtp` and `.hdb`:
```python
t = gml.Top('ibu_GMX.itp')
t.molecules[0].to_rtp('amber99sb-ildn.ff/aminoacids.rtp')  # automatically updates .hdb too
```

2. In the same Python session, update your FF's atomtypes.dat:

```
t.molecules[0].write_atomtypes('amber99sb-ildn.ff/atomtypes.dat')
```

If your residue should e.g. be recognized as covalently bound to an amino acid or nucleoside, add it to a local copy of `residuetypes.dat` (found in the directory where other .ff directories are), e.g.: 

```
IBA     Protein
DZ      DNA
RTQ     RNA
```

Such residues will be built into a protein/DNA/RNA chain. Note that for that to work, the `.rtp` entry also needs to contain bonds/impropers entries that connect the current residue to previous and/or next ones (here for proteins):

```
  [ bonds ]
        C    +N
  [ impropers ]
        N    -C    CA    HN
        C    CA    +N     O
```

These entries cannot be inferred from your parametrized `.itp` file, but not including them will cause your residue to be disconnected from the rest of the molecule, so check the edited file after running the above code.

3. Run `gmx pdb2gmx`:

```bash
gmx pdb2gmx -f system.pdb 
```
In the interactive view, the local version of the .ff will usually show as (1). If everything worked well, you will now have a `.top` file and a `.gro` file. However, the topology will still be missing the extra atomtypes defined in `ibu_GMX.itp`, so you need one more step.

4. Transfer the missing atomtypes:

```python
t = Top('topol.top')
t.add_parameters_from_file('ibuh_GMX.itp')
t.save_top('complete.top')
```

### Last step: system preparation

Finally, prepare the system (see [the system preparation tutorial](Automated-system-preparation) for more options):
```python
gml.prepare_system('complete.gro', topology='complete.top')  # or conf.gro from pathway 2
```

