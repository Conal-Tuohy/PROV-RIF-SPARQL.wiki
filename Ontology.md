## RIF-CS republished as CIDOC-CRM RDF

At present, the RIF-CS data is mapped to a single ontology - the Erlangen OWL version of CIDOC-CRM.

There are a number of additional ontologies which it might be useful to express the data in, most obviously for contributing to different resource discovery layers.

## General Notes

Eric Lease Morgan's [Linked Archival Metadata](http://sites.tufts.edu/liam/) ebook includes [visualizations of a few relevant ontologies](http://sites.tufts.edu/liam/2014/03/30/models/) and a list of related ontologies ["RDF ontologies for archival descriptions"](http://sites.tufts.edu/liam/2014/01/18/ontologies/).

Silvia Mazzini (via private email) suggests a combination of ontologies:
* [The Organization Ontology](http://www.w3.org/TR/vocab-org/) for agencies.
* [OAD](http://labs.regesta.com/progettoReload/wp-content/uploads/2013/08/oadNew.html), explicitly based on ISAD and EAD, with an [example of use](http://lod.xdams.org/reload/oad/uod/IT-ER-IBC-037032-001-001) for series.
* Possibly the [GoodRelations ontology's BusinessFunction class](http://purl.org/goodrelations/v1#BusinessFunction) for functions.

Arif Shaon (via private email) provides the following:

>At UNSW Library, we have used a combination of the following ontologies to describe a number of key concepts, including datasets, parties, projects, research methodology and research data management plans:
> * ANDS VITRO ontology (official link http://eresearch.griffith.edu.au/ANDS/vitro/ANDS-VITRO.owl appears to be broken; our local copy can be downloaded from https://dl.dropboxusercontent.com/u/100966680/ms21/ANDS-VITRO.owl)
> * Open Provenance Model (http://openprovenance.org/model/opmo)

And also...

>PREMIS, which we use for recording preservation metadata about our digital objects. As for describing research data and the associated research processes, CIDOC CRM is deemed too  complex for our use cases, and other metadata standards, such as Data Documentation Initiative (DDI) that has had wide adoption in various scientific communities, may be considered more efficient.  The Science and Technology Facilities Council (STFC), one of the 7 research councils in the UK, has adopted several DDI concepts to describe scientific workflows pertinent to its research partners that include University of Oxford and CERN. The STFC metadata model is described in http://www.ijdc.net/index.php/ijdc/article/viewFile/149/211

DDI's XML schema defines > 1000 elements and > 500 types. So the RIF-CS dataset we have occupies only a small fraction of that semantic space. Much of the model that deals with scientific experiments and parameters is out of scope. The high level entities in the model do have an obvious mapping to RIF-CS, where government agencies, with their statutory functions and archival record collections, can be construed to be research agencies with research programs producing scientific datasets. 

What value in adopting the schema for interoperability with or reuse of scientific research data facilities? for contributing to scientific data resource discovery layers? for providing to data repositories as ingest manifests (i.e. as metadata in a SIP) pointing to online resources (assuming there were digitised collections)?



## CERIF

[EuroCRIS](http://eurocris.org/)'s CERIF (Common European Research Information Format) is a data model built with XML, but also apparently can be expressed in RDF, according to [CERIF Linked Data](https://code.google.com/p/cerif-linked-data/) Google Code repository. The ontology is available here: https://code.google.com/p/cerif-linked-data/source/browse/trunk/spec/cerif/cerif.rdf but it's not clear how official or how widely used it is. NB at one time the ontology was available on the EuroCRIS site at http://www.eurocris.org/ontologies/cerif/1.3 but is now missing. 

## CIDOC-CRM

This is a high level "cultural heritage" ontology from the museum sector. Used in a number of projects, and supported by a community of practice. The [Erlangen CRM](http://lov.okfn.org/dataset/lov/vocabs/ecrm) is an expression of the ontology in OWL.

The CIDOC model includes the museological conceptions of collections and curation, provenance, and description by function, making it a good fit for the shape of PROV's data which is similarly conceived according to an archival model.

## AGLS

AGLS is an Australian Government metadata standard which has some applicability. There is an [RDF Schema for AGLS](http://www.agls.gov.au/schemas/rdfs/) and [guidelines for encoding AGLS in RDF](http://www.agls.gov.au/pdf/Guide%20to%20expressing%20AGLS%20metadata%20in%20RDF%20v1.0.PDF). However, as Karna O'Dea stressed in a private email "AGLS is discovery metadata and is  based on the item or resource so you can find it", and does not model the relationships between related contextual entities such as agencies and functions.

## AGLDWG

The Australian Government Linked Data Working Group is developing an ontology for datasets. The precise scope and rationale is unclear, but it merits investigation.

[AGLDW on GitHub](https://github.com/AGLDWG/TR/)

## Political Roles Ontology

Agency functions could also be represented according to the [Political Roles Ontology](http://speroni.web.cs.unibo.it/publications/daquino-2014-political-roles-ontology.pdf)




