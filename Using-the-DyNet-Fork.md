The intial versions of *fatdynet* did not require particularly many changes to the original *DyNet* source code,
and those changes could be documented on these wiki pages.  Beginning with version 0.2.3, zip support was added, which entailed too many changes to track in the same way.  The *DyNet* repository was consequently forked.  Then it
no longer made sense to separately track the several simple changes required of the original code.  These have been
incorporated into the fork and in some cases propagated back to the original project, although they have not necessarily
been included in a release.  It is therefore recommended that people interested in compiling *DyNet* for use in a
*fatdynet* way make use of this forked version.

Updated instructions are forthcoming...

The most important step is to add
```
-DENABLE_ZIP=ON -DENABLE_NONNATIVE=ON -DENABLE_RELOCATABLE=ON
```
to the cmake command that is otherwise used.
