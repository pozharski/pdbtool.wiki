This assumes "normal" circumstances - most atoms are in a single conformation with empty altloc indicator and multi-conformer atoms have altlocs as A,B,C, etc.

Read the model

> model = pdbtool.ReadPDBfile('hewl.pdb')

List the altlocs present in your model

> print(','.join(sorted(set([x.GetAltLoc() for x in model.atom_getter('altconf')]))))

and choose which conformer you will retain.  Let's say that you got alternate conformers with altlocs of A,B,C and you choose to retain those with A.  To remove alternate conformers B/C

> model.DeleteAtoms(model.atom_lister('altconf',acvalue='BC'))

Now reset the altloc for the conformer A atoms:


> for atom in model.atom_getter('altconf'):  
> &nbsp; atom.SetAltLoc(' ')


And finally, write out the model

> model.writePDB('hewl_noac.pdb')
