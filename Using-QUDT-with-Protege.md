### Disclaimer: The QUDT ontologies have been tested to load without error only in Protege 5.5.0, but not later releases. 

The easiest way to use QUDT in Protege is to load the latest versions of the QUDT graphs (schema and vocabularies) directly from the web. After starting Protege, follow these two steps:
1. Choose "Open from URI" from the file menu, and enter http://qudt.org/2.1/schema/facade/qudt
> The version of the "facade" file on the web loads the OWL schema (as compared to the "facade" file in the Git repository that loads the SHACL schema)
2. Click on the "+" in the "Direct Imports" pane and choose "_Import an ontology contained in a document located on the web_". When prompted, enter http://qudt.org/2.1/vocab/unit

