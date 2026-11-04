> **Draft for Board review.** This page is not yet linked from the wiki sidebar.

QUDT records the counterparts of its units, quantity kinds and constants in a small number of other collections. This page explains which collections those are, why others are not included, and what to do if you want to connect QUDT with a standard that is not on the list.

## What QUDT cross-references

QUDT links to collections that aim to cover units of measure **across all domains**, together with a few general reference sources. Each one has its own property in the QUDT schema:

| Collection | Property | Links to |
|---|---|---|
| UCUM | `qudt:ucumCode` | The UCUM code for a unit |
| UN/CEFACT Recommendation 20 | `qudt:uneceCommonCode` | The Rec 20 common code for a unit |
| IEC 61360 Common Data Dictionary | `qudt:iec61360Code` | The IRDI of the IEC CDD entry |
| Ontology of units of Measure (OM) | `qudt:omUnit` | The OM 2 resource |
| UDUNITS | `qudt:udunitsCode` | The UDUNITS unit string |
| SI Digital Framework (BIPM) | `qudt:siExactMatch` | The SI Digital Framework resource |
| ISO 80000 | `qudt:isoNormativeReference` | The ISO definition |
| ISO 4217 / ISO 24165 | `qudt:currencyCode` / `qudt:hasDTICode` | Currency codes and digital token identifiers |
| ECLASS | `qudt:eclassCode` | The IRDI of the ECLASS entry |
| Wikidata, DBpedia | `qudt:wikidataMatch`, `qudt:dbpediaMatch` | General knowledge-base items |

**Open question for the Board:** should ECLASS stay in this table as a cross-industry classification, or move to the next section?

Coverage of these links varies, and filling gaps is always welcome (see [#30](https://github.com/qudt/qudt-public-repo/issues/30)). Only add a link when you have checked the target. If you aren't sure, leave it out rather than guess.

## What QUDT does not cross-reference

Many standards in particular domains include their own list of units, limited to the ones their domain needs. Examples are building automation (BACnet), building information modelling (IFC), sensor data (SenML) and environmental science vocabularies (SWEET, NERC P06). QUDT does not add properties or links that point to these lists, for three reasons:

- **Maintenance.** Each domain list changes on its own schedule. Keeping hundreds of links to many such lists current inside QUDT would be work that falls on the QUDT maintainers. It is better done by the people who know the domain standard.
- **Direction.** A domain standard needs only a subset of QUDT. Linking from that subset to QUDT is simpler and more accurate than linking from all of QUDT to each domain standard.
- **Interoperability.** If each domain standard points to QUDT, they all share the same unit definitions, which is the cross-domain interoperability that QUDT is for.

This position has come up in several earlier threads: [#981](https://github.com/qudt/qudt-public-repo/issues/981#issuecomment-2407725906) (SenML), [#599](https://github.com/qudt/qudt-public-repo/issues/599) (IFC), [Discussion #1456](https://github.com/qudt/qudt-public-repo/discussions/1456) (SWEET) and [#597](https://github.com/qudt/qudt-public-repo/issues/597) (BACnet).

## Connecting a domain standard with QUDT

If you maintain or use a domain standard and want it to work with QUDT, you have three options:

1. **Reference QUDT from your standard.** Use QUDT unit and quantity kind IRIs directly, or link your own terms to them, for example with `skos:exactMatch`. NERC P06 and SWEET both take this approach.
2. **Publish a separate mapping.** A mapping file, such as one in [SSSOM](https://mapping-commons.github.io/sssom/) format, can be maintained alongside your standard. If it would be useful to the wider QUDT community, it can be contributed as a [community extension](https://github.com/qudt/qudt-public-repo/wiki/Advanced-User-Guide#2-contributing-a-qudt-community-extension).
3. **Request missing units or quantity kinds.** If your standard needs a unit or quantity kind that QUDT lacks, open an issue or submit a pull request following the [Unit](https://github.com/qudt/qudt-public-repo/wiki/Unit-Vocabulary-Submission-Guidelines) or [Quantity Kind](https://github.com/qudt/qudt-public-repo/wiki/QuantityKind-Vocabulary-Submission-Guidelines) submission guidelines. The new entries become part of QUDT itself, without a link back to your standard.

## Proposing a new cross-reference

If you think a collection belongs in the first table, open an issue that explains:

- why it covers units across domains rather than serving a single domain;
- how its identifiers are published and kept stable;
- who will populate and maintain the links.

If it is accepted, a property for it will be added to the QUDT schema.
