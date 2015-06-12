# Relations used in the Drosophila Anatomy Ontology

This document gives a brief description of each relation (object property) used in the DAO.  It is entirely possible that this document is out-of-date. For official documentation of relations, you should click the hyperlinks on this page, which resolve to object properties in the relations ontology (ro.owl), or access [ro.owl](http://purl.obolibrary.org/obo/ro.owl) directly.

## Mereology 

### [part_of](http://purl.obolibrary.org/obo/BFO_0000050)

### [has_part](http://purl.obolibrary.org/obo/BFO_0000051)

### overlaps

### connected_to

### contained_in

## Recording function

### capable_of

### capable_of_part_of

## Relations for the tracheal system

### tracheates

## Relations for the nervous system

The relations used for defining the relationships of neuron class to each other and to gross neuro-anatomy are defined in [Osumi-Sutherland _et al._ (2012)](http://bioinformatics.oxfordjournals.org/content/28/9/1262.full). Here is a brief summary:

### Recording what tract or nerve a neuron __fasciculates\_with__:

<some subclass of [neuron](http://purl.obolibrary.org/obo/CL_0000540)> fasiculates_with(http://purl.obolibrary.org/obo/RO_0002101) some <some subclass of ['neuron projection bundle'](http://purl.obolibrary.org/obo/CARO_0001001)’>

Entails: [overlaps](http://purl.obolibrary.org/obo/RO_0002131)

### Recording the innervation patterns of neurons

<some SubClassOf [neuron](http://purl.obolibrary.org/obo/CL_0000540)\> [__has\_synaptic\_terminal\_in__](http://purl.obolibrary.org/obo/RO_0002130) _some_ <unrestricted\>

NOTE - only covers chemical synapses.

Entails: 
* __overlaps__
* If X __has\_synaptic\_terminal\_in__ Y and Y [__part\_of__](http://purl.obolibrary.org/obo/BFO_0000050) Z__ then X __has\_synaptic\_terminal\_in__ Z


<some subclass of [neuron](http://purl.obolibrary.org/obo/CL_0000540)\> [__has\_presynaptic\_terminal\_in__ _some_](http://purl.obolibrary.org/obo/RO_0002113) <unrestricted\>
Entails 
* __has\_synaptic\_terminal\_in__
* If X __has\_presynaptic\_terminal\_in__ Y and Y __part\_of Z__ then X __has\_presynaptic\_terminal\_in__ Z


<some subclass of [neuron]\> [__has\_postsynaptic\_terminal\_in__](http://purl.obolibrary.org/obo/RO_0002110) _some_ <unrestricted\>
Entails 
* has_synaptic_terminal_in
* If X __has\_postsynaptic\_terminal\_in__ Y and Y __part\_of Z__ then X __has\_postsynaptic\_terminal\_in__ Z

### recording soma location for a neuron

<some SubClassOf [neuron](http://purl.obolibrary.org/obo/CL_0000540)\> [__has\_soma\_location__](http://purl.obolibrary.org/obo/RO_0002100) _some_ ['anatomical structure'](http://purl.obolibrary.org/obo/CARO_0000003)


## Recording the innervation patterns of tracts and nerves

innervates: Applies between a 'neuron projection bundle' and some region in which neurons that fasciculate with the bundle make or receive synaptic connections.

<some SubClassOf 'neuron projection bundle'> __innervates__ _some_ <unrestricted\>

## Recording the synaptic targets of neuron

<some SubClassOf [neuron](http://purl.obolibrary.org/obo/CL_0000540)\ or __part_of__ _some_ neuron\> [__synapsed_to__](http://purl.obolibrary.org/obo/RO_0002120) some <unrestricted\>

>unrestricted\> [__synapsed_by__](http://purl.obolibrary.org/obo/RO_0002103) _some_ <SubClassOf [neuron](http://purl.obolibrary.org/obo/CL_0000540)\ or __part_of__ _some_ neuron\>