
By "governance" we mean the following:


Governance is about establishing information artifacts, organizational structures, processes, policies and measures that help achieve strong participation across the organization for critical decisions affecting QUDT entities, properties and values. Governance groups can be established for specific purposes, such as approving enterprise requirements for units interoperability and may also be standing bodies with sustained responsibilities, such as establishing policies and monitoring compliance.


# Governance Artifacts
* Policies
* Principles
* Processes
* Issues
* Measures
## Governance Policies
* Adherence to procedures for compliance with our legal status as a 401(c)(3) Non-profit charity, incorporated in the state of California
* [Guidance on submissions](https://github.com/qudt/qudt-public-repo/wiki)
* Respect, where possible, for well-established symbols for units of measure, expressed in Unicode
* Grammar-based construction of UoM QNames
## Governance Principles
### 1. [The FAIR Guiding Principles](https://www.go-fair.org/fair-principles/)
#### Findable
* Globally unique identifiers for all concepts
* Metadata specified for each schema and vocabulary graph
* QUDT is registered with DOI, FAIRSharing.org, LOV, TriplyDB, BioPortal
* QUDT is cross-referenced by WikiData
#### Accessible
* A website is published at [https://qudt.org/](https://qudt.org/)
* A SPARQL endpoint is available at [http://www.qudt.org/fuseki](http://www.qudt.org/fuseki)
* A commercial exploration tool is available at [http://www.qudt.org/edg/tbl](http://www.qudt.org/edg/tbl)
* All graphs, classes and vocabulary instances are resolvable on the web
#### Interoperable
* All artifacts are represented in standard languages
* All vocabularies are expressed using RDF (Resource Description Framework)
* QUDT schemas are expressed in both OWL and SHACL
* Includes cross-references to the counterparts of its units, quantity kinds and constants in other collections, listed in [Cross-references to other standards](https://github.com/qudt/qudt-public-repo/wiki/Cross-references-to-other-standards)
#### Reusable
* Licensed under [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)
* Definitions are provided with normative and informative references
### 2. Symbols consistent with [NIST SP811](https://www.nist.gov/pml/special-publication-811)
### 3. Naming rules - as documented on [GitHub Wiki](https://github.com/qudt/qudt-public-repo/wiki/Unit-Vocabulary-Submission-Guidelines#qname-naming-rules)
## Provenance
* Provenance - source and expressions of derivation including supercedence
** "Nothing gets deleted unless it is incorrect"
* Existing non-conformant URIs remain, but equivalent conformant URIs are added
## Traceability 
* to other units of measure vocabularies: UCUM, UNECE, OM, IEC 61360
* to normative and informative references, including SI Brochure, 9th Edition
* to compliance assurance certification verification and validation
# Governance Processes
## Versioning and Configuration Management
* Named graphs with major.minor.point identifiers for releases
* Frequent repository updates using GitHub Pull Request mechanism
* Release schedule approximately every 1-2 months or after major changes
## Submission & Approval process
* Uses the GitHub Issues/Pull Request mechanism
* Review/approval required by at least one Board member
## Notification Processes
* Announcements on QUDT.org website and on [GitHub](https://github.com/qudt/qudt-public-repo/discussions/315)
* Discussion posts on the QUDT GitHub repository using Issues, Pull Requests, and GitHub Discussions
## Issue Resolution
* Strategic - handled by [QUDT.org Board](http://www.qudt.org/pages/BoardOfDirectors.html)
* Technical - handled by [Technical Advisory Board (TAB)](http://www.qudt.org/pages/TAB.html) when needed
## Quality Assurance
How QUDT content is assessed for completeness, consistency and correctness
* (SPARQL) Queries for QA V&V
* Validation checks using (SHACL) rules
* Continuous Integration (CI) workflows run on GitHub Actions, validating pull requests and gating releases# Governance Measures
Metrics (in planning) for:
* consistency
* completeness
* correctness
* compliance