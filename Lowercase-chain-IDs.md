This obviously assumes that all the chain IDs initially are uppercase.

Read the model

> model = pdbtool.ReadPDBfile('hewl.pdb')

If you'd like to check what the current chains are do this

> print(','.join(sorted(set([x.GetChain() for x in model.atom_getter()]))))

Now change the chain IDs to lowercase

> for atom in model.atom_getter():  
> &nbsp; atom.SetChain(atom.GetChain().lower())

And finally, write out the model

> model.writePDB('hewl_lower.pdb')

