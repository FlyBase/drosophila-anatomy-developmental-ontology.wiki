# Download Guide

The Drosophila anatomy and development ontologies are released under Creative Commons license [CC-BY 3.0](http://creativecommons.org/licenses/by/3.0/)

![CC-BY-3.0](http://i.creativecommons.org/l/by/3.0/88x31.png)

This is the standard license for OBO foundry ontologies. Please see our [attribution](Attribution) page for details of how to acknowledge us.

We respectfully ask that if you do re-use either ontology as the basis for your own ontology development work, you do not mint new URIs following the same pattern as used for these two ontologies. 
 
   `Anatomy: http://purl.obolibrary.org/obo/FBbt_\d{8}  - corresponding to OBO id FBbt:\d{8}.` 
   `Development: http://purl.obolibrary.org/obo/FBdv_\d{8}  - corresponding to OBO id FBdv:\d{8}`

The ontologies are available in various forms from http://purl.obolibrary.org/obo/fbbt/ for anatomy and http://purl.obolibrary.org/obo/fbdv/ for development.  Dated releases can be found in subdirectories under these URLs named using the pattern YYYY-MM-DD{a-z}. 

The following describes the various available versions, with a mapping to historical versions using an older file naming system:


## Full (non-classified) versions 

The full versions have terms imported from external ontologies, for example, the anatomy ontology has imported terms from the Gene Ontology Biological Process branch (used to classify anatomical structures by function).  Full versions also contain many equivalent class axioms, which are used to infer much of the class hierarchy. They are therefore only really usable with the aid of an OWL reasoner.  The expressiveness of both ontologies is almost entirely within [OWL2EL](http://www.w3.org/TR/owl2-profiles/#OWL_2_EL) and so for almost all purposes, the [elk reasoner](https://code.google.com/p/elk-reasoner/) can be used for both ontologies.

* Full version of anatomy ontology in OWL - [latest version](http://purl.obolibrary.org/obo/fbbt/fbbt-non-classified.owl); [historical versions](http://obo.cvs.sourceforge.net/viewvc/obo/obo/ontology/anatomy/gross_anatomy/animal_gross_anatomy/fly/fly_anatomy_XP.owl?view=log)
* Full version of anatomy ontology in OBO (lacks some OWL-only axioms)-  [latest version](http://purl.obolibrary.org/obo/fbbt/fbbt-non-classified.obo);  ; [historical versions](http://obo.cvs.sourceforge.net/viewvc/obo/obo/ontology/anatomy/gross_anatomy/animal_gross_anatomy/fly/fly_anatomy_XP.obo?view=log)
* Full version of development ontology in OWL [latest version](http://purl.obolibrary.org/obo/fbdv/fbdv-non-classified.owl)
* Full version of development ontology in OBO [latest version](http://purl.obolibrary.org/obo/fbdv/fbdv-non-classified.obo)

## Simple versions

We expect that most end\-users will use a simple pre\-reasoned version in OBO format.  In this version, all inferred classifications are instantiated, all Equivalent Class axioms are relaxed to SubClassOf axiom, and all imported classes (e.g. GO terms) are removed.

* simple version of anatomy ontology in OBO: [latest version](http://purl.obolibrary.org/obo/fbbt/fbbt-simple.obo); [historical versions](http://obo.cvs.sourceforge.net/viewvc/obo/obo/ontology/anatomy/gross_anatomy/animal_gross_anatomy/fly/fly_anatomy.obo?view=log)
* simple version of anatomy ontology in OWL: [latest version](http://purl.obolibrary.org/obo/fbbt/fbbt-simple.owl); [historical versions](http://obo.cvs.sourceforge.net/viewvc/obo/obo/ontology/anatomy/gross_anatomy/animal_gross_anatomy/fly/fly_anatomy.owl?view=log)
* simple version of development ontology in OBO: [latest version](http://purl.obolibrary.org/obo/fbdv/fbdv-simple.obo); [historical versions](http://obo.cvs.sourceforge.net/viewvc/obo/obo/ontology/developmental/animal_development/fly/fly_development.obo?view=log)
* simple version of development ontology in OWL: [latest version](http://purl.obolibrary.org/obo/fbdv/fbdv-simple.owl); (see obo version for history)

## Relaxed versions

Relaxed versions are identical to simple versions except that they retain imported classes.

* relaxed version of anatomy ontology in OBO - [latest version](http://purl.obolibrary.org/obo/fbbt/fbbt-relaxed.obo)
* relaxed version of anatomy ontology in OWL - [latest version](http://purl.obolibrary.org/obo/fbbt/fbbt-relaxed.owl)
* relaxed version of development ontology in OBO [latest version](http://purl.obolibrary.org/obo/fbdv/fbdv-relaxed.obo)
* relaxed version of development ontology in OWL - [latest version](http://purl.obolibrary.org/obo/fbdv/fbdv-relaxed.owl)

## Basic version

Traditionally OBO ontologies were all directed acyclic graphs ([DAGs](http://en.wikipedia.org/wiki/Directed_acyclic_graph)).  Much software was built based on assuming a DAG as input along with a variety of other restrictions.  In order to provide continued support for this legacy software, we provide -basic.obo version. This conforms to an [official OBO sublanguage specification](http://oboformat.googlecode.com/svn/trunk/doc/obo-syntax.html#6) (see link for details).  In order to avoid cycles, relations are restricted to part_of and develops_from.

* basic version of anatomy ontology in OBO - [latest version](http://purl.obolibrary.org/obo/fbbt/fbbt-basic.obo)