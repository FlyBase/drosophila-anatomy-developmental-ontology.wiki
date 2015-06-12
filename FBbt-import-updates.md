# FBbt import updates

A [Jenkins job](https://kyala.gen.cam.ac.uk:8443/view/FBbt_SF/job/FBbt_SF_trunk_update_GO/) updates FBbt in the trunk to the latest GO every time GO is updated.  This update also checks for consistency of the resulting ontology. To update GO in the trunk, simply save the file fbbt-merged, produced by this job, over fbbt-edit.obo in the trunk.  You should, of course, keep the name 'fbbt-edit.obo'

Note - fbbt no longer imports from CHEBI.  It does use a few PATO terms, so this job should be extended in future to add a PATO update.

## Technical details:

[FBbt GO update](https://sourceforge.net/p/fbbtdv/code/HEAD/tree/fbbt/src/trunk/tools/fbbt_GO_update.sh) uses OORT to update all terms used in axioms on FBbt terms and pull terms and relationships on all paths to root for these terms.
