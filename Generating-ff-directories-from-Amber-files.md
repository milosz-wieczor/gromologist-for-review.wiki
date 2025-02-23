### Problem:
There is a force field available in Amber that you want to start routinely using for Gromacs, but for any reason the idea of using TLeap and converting the .prmtop to Gromacs with Parmed does not work for you. You would like to have a Gromacs `.ff` directory to use with `gmx pdb2gmx`, but converting it manually is a lot of work.

### Solution workflow:
1. Find or define an Amber `leaprc` file that sources the force field.
2. Run the conversion command in Gromologist.
3. Check that a sample file correctly passes `gmx pdb2gmx` and `gmx grompp`.
4. If needed, repeat for other domain-specific force fields (e.g. protein and RNA), and merge according to [this tutorial](Topologies-from-separate-force-fields).

### Code and commands

Remember to first run `import gromologist as gml`, or add it to your `~/.python-startup.py`!

1. Locate the Ambertools' `dat/leap/cmd` directory that stores the templates for individual force fields, e.g. `ambertools-22.3/dat/leap/cmd/leaprc.protein.ff15ipq`. It will typically contain the following lines:

```
parm15ipq = loadamberparams parm15ipq_10.3.dat
loadOff amino15ipq_10.0.lib
loadOff aminoct15ipq_10.0.lib
loadOff aminont15ipq_10.0.lib
```

that specify parameter files (`.dat` and `frcmod`) and residue templates (`.lib`). If you wish to create your own `leaprc` file, these will be the directives that will be parsed to convert Amber files to Gromacs topologies.

2. Use the `gml.amber2gmxFF` command:

```python
gml.amber2gmxFF('/home/me/Downloads/amber22/dat/leap/cmd/leaprc.protein.ff15ipq', 'amber15ipq')
```

to create 'amber15ipq.ff'. If there exists a similar Gromacs `.ff` directory that will provide compatible auxiliary files (hydrogen databases, termini processing, atom types etc.), you can specify it - these files will be transferred for your convenience:

```python
gml.amber2gmxFF('/home/me/Downloads/amber22/dat/leap/cmd/leaprc.protein.ff15ipq', 'amber15ipq', base_ff='amber03.ff')
```

If you want to include additional files, such as water model parameters, that are not part of the `leaprc`, you can add them too:

```python
gml.amber2gmxFF('/home/me/Downloads/amber22/dat/leap/cmd/leaprc.protein.ff15ipq', 'amber15ipq', base_ff='amber03.ff', extra_files=["frcmod.tip3p", "solvents.lib"])
```

And finally, if you're using a local `leaprc` file that makes reference to Amber files, you should specify the Amber path separately:

```python
gml.amber2gmxFF('leaprc.protein.ff15ipq', 'amber15ipq', base_ff='amber03.ff', extra_files=["frcmod.tip3p", "solvents.lib"], amber_dir='/home/me/Downloads/amber22/dat/leap')
```

3. Now validate the FF directory with a sample case:

```bash
wget https://files.rcsb.org/download/1OXZ.pdb
gmx pdb2gmx -f 1OXZ.pdb  --ff amber15ipq --water tip3p
p -c "exec(\"import gromologist as gml\ngml.gen_mdp('test.mdp')\")"
gmx grompp -f test.mdp -p topol.top -c conf.gro -maxwarn 1
```

Look out for messages from `amber2gmxFF` that will notify you of missing atom types - they might help you debug any problems at this stage. If the problems persist, report an issue!

Typical issues will include:
`No default Improper Dih. types` - Amber sometimes uses different improper dihedral numbering; this is fixed semi-automatically as much as possible, but not all cases can be automated (???).

`Atom type DR (residue O3P) not found in atomtype database` - Sometimes obscure solvent models contain dummy atoms that are not properly defined in auxiliary files; simply go to the `.rtp` file, find the entry that contains it, and remove it.

4. It's generally dangerous to mix different force field templates, as repeating atom types or interaction terms can be redefined with conflicting parameters. If you wish to source e.g. a protein and RNA force field, it's best to perform steps 1-3 in separate directories, and then use the ["Topologies from separate force fields"](Topologies-from-separate-force-fields) tutorial to combine them in a secure manner.