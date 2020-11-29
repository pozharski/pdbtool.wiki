### PISA use

It is important to focus on protein structures rather than crystal contacts.  Some crystal contacts are ignored automatically when you use asymmetric unit contents - however, this would still include NCS contacts and ignore protein oligomerization state.  There is probably no perfect high throughput solution to this, but grabbing oligomerization states from PISA database is probably the best option available.

To set up data mining in this way, you need to download entries from PISA server itself.  Go to https://www.ebi.ac.uk/pdbe/pisa/ and launch PISA.  Activate "Database Searches" option.  I would advise against downloading the whole list, as it will include few crazy large items that may take long time to process.  Individual searches can be introduced one by one if needed.

Models will be downloaded from PISA server as needed (except for monomers that will be downloaded directly from PDB).  That could be a large chunk of data (>80Gb) and we certainly don't want to download it more than once.  To avoid that, you can set up an environmental variable PISA_PATH to tell the program where to look for structural models, e.g. (bash)

```export PISA_PATH=SHOME/pisa_download```







