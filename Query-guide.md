# Querying the DAO with OWL

## How to query for classes

If you only need classes, all of these queries can be run most efficiently on the relaxed version of the ontology (see [download guide](https://github.com/mmc46/drosophila-anatomy-developmental-ontology/wiki/Download-guide)) using Protege 4 with the [FaCT++](https://code.google.com/p/factplusplus/) or [JFACT](https://sourceforge.net/projects/jfact/) reasoner.

## How to query for individuals

If you wish to query over large numbers of individual (e.g. [the VFB image annotation set](https://sourceforge.net/p/fbbtdv/code/HEAD/tree/fbbt/trunk/individuals/VFB/)), then the only reasoner that will cope is the [elk reasoner](https://code.google.com/p/elk-reasoner/).  At the time of writing, queries with elk require rolling named probe classes and asserting these to be equivalent to the query class expression.  However, this may change with newer versions of elk.

## Query examples

### Queries for neurons

Queries for neurons 

To query for neurons with some part in any structure: neuron _that_ __overlaps__ _some_ X.  The results of this query subsume those of the ones that follow:

* To query for neurons that have synaptic terminals in some brain region: 
neuron _that_ __has\_synaptic\_terminal\_in__ _some_ X
* To query for neurons that have presynaptic terminals in some brain region: 
neuron _that_ __has\_presynaptic\_terminal\_in__ _some_ X
* To query for neurons that have postsynaptic terminals in some brain region: 
neuron _that_ __has\_postsynaptic\_terminal\_in__ _some_ X
* To query for neurons that fasciculate with some specific tract or nerve: 
neuron _that_ __fasciculates\_with__ _some_ X

### Queries for structures by function using GO

__capable\_of\_part\_of__ _some_ \<GO biological process\>
