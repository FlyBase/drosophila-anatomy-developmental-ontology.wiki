# Guide to querying FlyBase chado for annotations with the anatomy and development ontologies


FlyBase is the biggest user of the Drosophila anatomy and Development ontologies.  It maintains very  large sets of annotation of Drosophila phenotypes and of the expression patterns of the gene products of genes and transgenes.  This page is intended as a guide for querying these annotations in the FlyBase CHADO database.

## Accessing FlyBase CHADO

Details for connecting an open server hosting the latest version of FlyBase chado can be found [here](http://gmod.org/wiki/Public_Chado_Databases).
Copies of the FlyBase CHADO database can be downloaded from [here](http://flybase.org/static_pages/downloads/archivedata3.html).

## Representation of ontologies in FlyBase

TBA

## Phenotype queries

~~~~~~
:::sql

-- genotype (as text string only) to phenotype anatomy
SELECT g.uniquename as genotype, acv.name as aname, adb.name obs_id, adbx.accession as obs_acc
FROM cvterm acv 
JOIN phenotype p on (acv.cvterm_id = p.observable_id)
JOIN phenstatement ps on (ps.phenotype_id=p.phenotype_id)
JOIN genotype g on (ps.genotype_id = g.genotype_id)
JOIN dbxref adbx on (acv.dbxref_id=adbx.dbxref_id)
JOIN db adb on (adbx.db_id=adb.db_id)
WHERE adb.name in ('FBbt', 'GO')
AND c.name != 'unspecified'; -- Note - this is not strictly necessary given the restriction to FBbt and GO


-- pub + feature to phenotype_anatomy (note pretty straighforward to pull out pubmed id for refs where present)
SELECT pub.uniquename, pub.miniref, f.name as fname, f.uniquename as feature_id, acv.name as aname, adb.name obs_id, adbx.accession as obs_acc
FROM cvterm acv 
JOIN phenotype p on (acv.cvterm_id = p.observable_id)
JOIN phenstatement ps on (ps.phenotype_id=p.phenotype_id)
JOIN pub on (ps.pub_id=pub.pub_id)
JOIN feature_genotype fg on (ps.genotype_id = fg.genotype_id)
JOIN feature f on (fg.feature_id=f.feature_id)
JOIN dbxref adbx on (acv.dbxref_id=adbx.dbxref_id)
JOIN db adb on (adbx.db_id=adb.db_id)
WHERE adb.name in ('FBbt', 'GO')
AND c.name != 'unspecified;' -- Note - this is not strictly necessary given the restriction to FBbt and GO

~~~~~~


## Expression queries

TBA

### Query for a basic association between anatomy and gene expression

~~~~~~
:::sql
SELECT fbbt.name as anatomy, db.name, dbx.accession, gene.name AS gene_name, gene.uniquename as fbgn, pub.miniref, pub.uniquename AS fbrf  -- Drop last 2 if you don't care about pubs
FROM feature_expression fe
JOIN expression_cvterm ec ON (ec.expression_id=fe.expression_id)
JOIN cvterm fbbt ON (ec.cvterm_id=fbbt.cvterm_id)
JOIN dbxref dbx ON (fbbt.dbxref_id=dbx.dbxref_id)
JOIN db ON (db.db_id=dbx.db_id)
JOIN pub ON (fe.pub_id=pub.pub_id) -- drop if you don't care about pubs
JOIN feature_relationship fr ON (fr.subject_id=fe.feature_id)
JOIN cvterm rel ON (fr.type_id=rel.cvterm_id)
JOIN feature gene ON (fr.object_id=gene.feature_id) 
JOIN feature gene_prod ON (fr.subject_id=gene_prod.feature_id)
WHERE db.name = 'FBbt' -- limits to anatomy ontology - ids are decomposed into db and accession in chado, e.g. FBbt:00000001 -> db.name = 'FBbt'  dbxref.accession = '00000001'
AND rel.name='associated_with' 
AND gene.uniquename like 'FBgn%' -- retricts to genes
AND gene_prod.uniquename like 'FBtr%' -- restricts to transcripts, remove if you want peptides too.  For peptides only use FBpp
order by fbbt.name limit 10; -- to demo output
~~~~~~

### Query for a basic association between anatomy and transgene expression

TBA