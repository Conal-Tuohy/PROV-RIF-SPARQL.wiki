# PROV-RIF-SPARQL wiki

This project is a metadata publishing gateway which takes metadata in RIF-CS format from an OAI-PMH server, converts it to RDF, stores the RDF in a SPARQL graph store, and queries the RDF to produce data files for a network visualization and resource discovery tool.

## OAI-PMH server

The [OAI-PMH server](OAI-PMH) publishes the archival metadata as RIF-CS records, which are harvested and converted to RDF graphs.

## SPARQL database

[[Fuseki]] is the SPARQL database which stores RDF graphs and executes SPARQL queries over the aggregated data.

## XProc interpreter

XMLCalabash is the XProc interpreter which executes the metadata processing pipeline.

## Ontology

The [[ontologies|Ontology]] are the RDF-based data models into which the RIF-CS data are converted.