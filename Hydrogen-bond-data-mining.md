### PISA use

It is important to focus on protein structures rather than crystal contacts.  Some crystal contacts are ignored automatically when you use asymmetric unit contents - however, this would still include NCS contacts and ignore protein oligomerization state.  There is probably no perfect high throughput solution to this, but grabbing oligomerization states from PISA database is probably the best option available.

To set up data mining in this way, you need to download entries from PISA server itself.  Go to https://www.ebi.ac.uk/pdbe/pisa/ and launch PISA.  Activate "Database Searches" option.  I would advise against downloading the whole list, as it will include few crazy large items that may take long time to process.  Individual searches can be introduced one by one if needed.  The resulting file contains information about individual entries and looks like this

```
   Hit  PDB     mm  Sym.           Space       ASA        BSA      Delta G
   No.  code   size num.           group       sq.A       sq.A     kcal/mol
     1  4rym     1   1         P 21 21 21     8638.7        0.0        0.0
     2  4ryq     1   1         P 21 21 21     7885.0        0.0        0.0
...
```

Models will be downloaded from PISA server as needed (except for monomers that will be downloaded directly from PDB).  That could be a large chunk of data (>80Gb) and we certainly don't want to download it more than once.  To avoid that, you can set up an environmental variable PISA_PATH to tell the program where to look for structural models, e.g. (bash)

```export PISA_PATH=SHOME/pisa_download```

Now we are ready to import entries into "PISA database".

```pisaset.py -i pisa.dat```

This will create pisa.sqlite which will contain SQLite database with PISA entries.  Importantly,
* You can add more PISA entries later by repeating this - existing file gets updated
* This might be slow since script not only creates the database, but also downloads PDB entries from PISA server

### Build the dataset

This scripts mines all the structures listed in pisa.sqlite for candidates of specific type of hydrogen bond.  Under the hood, this is a rather primitive tool that simply finds all possible pairs of polar atoms with a distance cutoff (defaults to 3.2A).

```hbpisa.py -b AnionicToAnionic```

To obtain the list of hydrogen bond types known to the program, use

```hbinfo.py```

Obviously, hbpisa will take some time to run, depending on your system could be hours or even days.  Now that the raw dataset is built, it may need to be cleaned up.

### Filtering hydrogen bonds

This is what hbfilter script is for.  Use examples:

```hbfilter.py --mmsize 2,4```
This filters based on protein oligomerization state as determined by PISA (here, only bonds from dimers and tetramers will be selected).

```hbfilter.py --no-metals```
This one will be rather slow as it needs to go back to structure entries and look for atoms that are coordinating metal ions (and remove them).

```hbfilter.py --res2 ASP```
This is useful when bond type used allows for more than one residue type.  For example, SerOGtoAnionic will select Ser-Glu and Ser-Asp bonds.  If later you are looking to analyze just Ser-Glu bonds, this filter can be used to modify the dataset.

```hbfilter.py --same-residue```
Rather narrow filter.  For example, you can filter for Asp-Asp and Glu-Glu bonds in the general AnionicToAnionic set.

```hbfilter.py --hbtype SerOGtoAnionic --pvalue 0.05```
For hydrogen bonds that have defined probability models, you can limit entries to only those that can be considered bonafide bonds. 

### Visualizing geometry distributions

This can be done with datcontur.py. 

### Cluster analysis and DAT kernel refinement

DAT here stands for Distance-Angle-Torsion.  Model assumption is that hydrogen bonds are normally distributed around certain points in DAT space, with more than single center possible.  Such parameters are already available for some hydrogen bonds and can be further refined with datrefine.py

```datrefine.py --sqlpath hbfiltered.sqlite --torshift 90 -b AnionicToAnionic```

This runs K-means clustering of hydrogen bonds in the database, followed by quick estimate of parameters for each cluster.