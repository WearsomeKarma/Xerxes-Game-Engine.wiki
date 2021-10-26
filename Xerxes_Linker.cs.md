# **Xerxes_Linker**

Responsible for establishing global definitions for engine object ancestries, and sealing rooted ancestries.
In other words, associations underneath and over objects are made final here, and their means of communication are made final as well.

## Creating Global Ancestries

Best practice is to establish the ancestry in the engine object's constructor using Xerxes_Linker?.Begin_Ancestry(engine_object).
The null conditional operator is necessary if an object's runtime ancestry is already defined. 