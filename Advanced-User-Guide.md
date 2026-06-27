## Contents

- [1. Integrating QUDT into your application](#1-integrating-qudt-into-your-application)
  - [A. Extending the qudt:QuantityKind vocabulary](#a-extending-the-qudtquantitykind-vocabulary)
- [2. Contributing a QUDT Community Extension](#2-contributing-a-qudt-community-extension)
  - [2.1 Using Extensions by Importing](#21-using-extensions-by-importing)
  - [2.2 Validating an Extension](#22-validating-an-extension)
  - [2.3 Building a Custom All-in-One File with Maven](#23-building-a-custom-all-in-one-file-with-maven)
  - [2.4 Where to Find Extension Files](#24-where-to-find-extension-files)
  - [2.5 Contributing an Extension](#25-contributing-an-extension)
- [3. Discussion of absolute and difference measurements](#3-discussion-of-absolute-and-difference-measurements)
- [4. Computing applicable units for a QuantityKind](#4-computing-applicable-units-for-a-quantitykind)
- [5. Using the OWL schema instead of the SHACL schema](#5-using-the-owl-schema-instead-of-the-shacl-schema)


## 1. Integrating QUDT into your application

The simplest way of using QUDT in an application was given in the [Simple use case](https://github.com/qudt/qudt-public-repo/wiki/User-Guide-for-QUDT#1-simple-use-case). In this section we will step through some increasingly complex examples that illustrate how to extend and customize the QUDT ontologies and vocabularies.



### A. Extending the qudt:QuantityKind vocabulary
What if you are measuring or controlling some property that is not defined in the qudt:QuantityKind vocabulary? Or what if the qudt:QuantityKind is too general for your needs? This is where you might want to define your own quantity kinds. However, because qudt:QuantityKind is a class with many properties you might not want to deal with, there is a simpler class called qudt:UserQuantityKind. All you need to do is to create an instance of qudt:UserQuantityKind to meet your needs. 

Here's an example. Perhaps the concept of the triple-point temperature is relevant and useful to you. Currently QUDT does not define such a quantity kind. 



In your specialized vocabulary graph, you would define your specialized QuantityKind - call it TriplePointTemperature.

```
myQuantityKinds:TriplePointTemperature
  rdf:type qudt:UserQuantityKind ;
  qudt:hasQuantityKind quantitykind:Temperature ;
  rdfs:label "The triple point temperature for a given substance" ;
  qudt:specializationOf quantitykind:Temperature ;
.
```

The qudt:hasQuantityKind property allows your new quantity kind to be "plugged in" to the QUDT population, with the appropriate dimension vectors, etc. The qudt:specializationOf property further asserts that your new quantity kind is a genuine, commensurable specialization of quantitykind:Temperature (rather than, say, just your own alias) — meaning a triple-point temperature is convertible with, and comparable to, an ordinary temperature. (See [Commensurability, Composition, Semantics and Context](https://github.com/qudt/qudt-public-repo/wiki/Commensurability-Composition-Semantics-and-Context) for how qudt:specializationOf differs from the non-commensurable qudt:organizedUnder.)

You could also define your own Quantity subClass for your measurements - let's call it MeasuredTriplePoint. You will make instances of this class when you store measurements. (As in the [Simple Use Case](https://github.com/qudt/qudt-public-repo/wiki/User-Guide-for-QUDT#1-simple-use-case), you could just directly make instances of qudt:Quantity, but it might be harder to deal with them as a set that way).

```
mySchema:MeasuredTriplePoint
  rdf:type owl:Class ;
  rdfs:label "The set of triple point measurements" ;
  rdfs:subClassOf qudt:Quantity ;
.
```

...and in your measurement data graph, you store your measurements:

```
myMeasurements:TriplePoint_Propane
  rdf:type mySchema:MeasuredTriplePoint ;
  qudt:hasQuantityKind myQuantityKinds:TriplePointTemperature ;
  rdfs:label "Propane triple point" ;
  qudt:hasUnit unit:DEG_C ;
  qudt:value "-187.68" ;
.
```

![Triple point diagram](https://github.com/qudt/qudt-public-repo/wiki/Triple-point-diagram.svg)
Note that in this diagram, your own definitions are shown in orange, and the QUDT definitions are in blue. Classes are ovals, instances are rectangles.


## 2. Contributing a QUDT Community Extension

Community extensions allow communities and individual users to define new, specialized terms — such as domain-specific units and quantity kinds — or to modify the behavior of existing QUDT terms, such as aligning QUDT classes with terms from other vocabularies. Extensions are intended to coexist cleanly with the core QUDT ontology without requiring changes to it.

Existing community extensions include:

- **`qudt-skos-integration`** — declares `qudt:Concept` as a subclass of `skos:Concept`, making QUDT interoperable with SKOS-based systems 
- **`loop3d`** — units vocabulary for the [Loop3D](https://loop3d.org/) geosciences community
- **`propulsion`** — units and quantity kinds for aerospace propulsion applications

---

### 2.1 Using Extensions by Importing

An extension is published as one or more RDF graphs, each with its own IRI. An extension does **not** have to be a single self-contained file — it may comprise several graphs, and QUDT's own repository organizes its extensions this way. An extension can also contain more than vocabulary additions:

- **Vocabulary extensions** add new units and/or quantity kinds. For example, the `propulsion` extension is delivered as two graphs, one for units and one for quantity kinds.
- **Schema extensions** modify the behavior of existing QUDT terms (as introduced in [§2](#2-contributing-a-qudt-community-extension)). For example, the `qudt-skos-integration` extension declares `qudt:Concept` as a subclass of `skos:Concept`.

You use an extension by importing the graph(s) you need into your own ontology, alongside the QUDT all-in-one graph.

> **The QUDT all-in-one graphs do not contain any extensions.** The combined `qudt-all` files shipped in each Release deliberately exclude community extensions, so that these files do not grow without bound as extensions accumulate. Extensions are always imported separately, as shown below.

**For SHACL users:**

```turtle
<http://example.org/my-ontology>
  a owl:Ontology ;
  owl:imports <https://qudt.org/shacl/qudt-all> ;
  owl:imports <https://qudt.org/extension/propulsion/vocab/unit> ;
  owl:imports <http://qudt.org/extension/propulsion/vocab/quantitykind> .
```

**For OWL users:**

```turtle
<http://example.org/my-ontology>
  a owl:Ontology ;
  owl:imports <https://qudt.org/qudt-all> ;
  owl:imports <https://qudt.org/extension/propulsion/vocab/unit> ;
  owl:imports <http://qudt.org/extension/propulsion/vocab/quantitykind> .
```

A schema extension is imported in exactly the same way — it is just another graph. For example, to add the SKOS integration to either of the configurations above, add:

```turtle
  owl:imports <https://qudt.org/community/extensions/qudt-skos-integration> .
```

When importing by URI, your ontology tool will dereference the URI against the QUDT web server, which serves the current release. If you need a pinned version, use the versioned IRI form, e.g. `https://qudt.org/3.2.1/extension/propulsion/vocab/unit`.

---

### 2.2 Validating an Extension

Before submitting an extension or including it in a custom all-in-one build, validate it against the core QUDT graphs using the Maven build's supported-extensions mechanism. This is separate from the all-in-one build step and performs integration checking:

```bash
mvn -Dqudt.supported.extensions=propulsion install
```

This verifies that:
- The extension source files are found in the expected locations by convention
- The extension graphs merge cleanly with the core QUDT vocabulary graphs
- No conflicts arise with existing units or quantity kind definitions

Fix any reported errors before proceeding. Once validation passes, you can optionally produce a bundled artifact using the `qudt.allInOne.extensions` property described in [§2.3](#23-building-a-custom-all-in-one-file-with-maven).

---

### 2.3 Building a Custom All-in-One File with Maven

If you need a single self-contained file — for example, for loading into a SPARQL endpoint — you can build a customized all-in-one bundle from the QUDT source repository using Maven.

**Prerequisites:** Java and Maven installed; clone of [qudt/qudt-public-repo](https://github.com/qudt/qudt-public-repo).

To build an all-in-one bundle that includes one or more community extensions:

```bash
mvn -Dqudt.allInOne.extensions=propulsion install
```

To include multiple extensions, separate the IDs with commas:

```bash
mvn -Dqudt.allInOne.extensions=propulsion,loop3d install
```

The resulting files are written to `target/dist/`. The all-in-one OWL and SHACL bundles in that folder will include the core QUDT graphs plus the specified extension vocabularies.

Final note: If you want to both validate and bundle, say, the propulsion and loop3d extensions, the command would be:

```
mvn -Dqudt.supported.extensions=propulsion,loop3d -Dqudt.allInOne.extensions=propulsion,loop3d install
```


---

### 2.4 Where to Find Extension Files

#### In GitHub (source)

| Location | Contents |
|---|---|
| `src/main/rdf/community/extensions/{id}/` | Community vocabulary extensions (e.g. `propulsion/`, `loop3d/`) |

#### In a Release (ready to use)

Each GitHub Release includes a zip archive whose contents are the built `dist/` folder. Extension files are found at the top level of the extracted archive:

| Location | Contents |
|---|---|
| `community/extensions/{id}/` | Built community vocabulary extensions |

The versionless URIs (e.g. `https://qudt.org/extension/propulsion/vocab/unit`) always resolve to the current release.

---

### 2.5 Contributing an Extension

Community extensions are welcomed. Use an existing extension such as `propulsion` as a template. By convention, each community extension lives in its own folder under `src/main/rdf/community/extensions/{id}/` and includes a file such as:

| File | Contents |
|---|---|
| `VOCAB_QUDT-{ID}-UNITS.ttl` | New or extended unit definitions |
| `VOCAB_QUDT-{ID}-QUANTITY-KINDS.ttl` | New or extended quantity kind definitions |

Run the validation step in [§2.2](#22-validating-an-extension) before submitting. Then open a pull request against [qudt/qudt-public-repo](https://github.com/qudt/qudt-public-repo).

## 3. Discussion of absolute and difference measurements

Please follow [link](https://github.com/qudt/qudt-public-repo/wiki/Support-for-measures-of-absolute-values-and-for-intervals-(differences))

## 4. Computing applicable units for a QuantityKind

The core QUDT schema pattern shown in the [Introductory User Guide](https://github.com/qudt/qudt-public-repo/wiki/User-Guide-for-QUDT#contents) shows the relation from a Unit instance to a QuantityKind instance using the qudt:unitForQuantityKind property. But how do you find out all the units that are commonly used to measure a given QuantityKind? It would be unmanageable for every applicable Unit to point to every relevant QuantityKind. Instead, the QUDT ontology includes an algorithm (implemented in both OWL and SHACL) that calculates the applicable units for a quantity kind according to the algorithm below.

![Computing applicable units for a quantity kind](https://github.com/qudt/qudt-public-repo/wiki/ApplicableUnitsAlgorithm.svg)

In the abbreviated view shown in the figure, the applicable units for Power are BTU/Hour and Watt, because both of those units link to the quantity kind Power via qudt:unitForQuantityKind. Electric Power has only Watt linked directly, so by step 2 its applicable unit is Watt and not BTU/Hour. Apparent Power and Non-active Power each have a single directly-linked unit — Volt-Amp and Volt-Amp Reactive respectively — and by step 2 those (and only those) are their applicable units. Active Power and Reactive Power have no directly-linked unit of their own, so by step 3 each inherits the applicable units of its nearest qudt:specializationOf parent: Active Power from Electric Power (giving it Watt), and Reactive Power from Non-active Power (giving it Volt-Amp Reactive).

Crucially, the step-3 roll-up follows only qudt:specializationOf, the commensurable-specialisation relation — not qudt:organizedUnder. Apparent Power and Non-active Power are organized under Electric Power purely for navigation and are not commensurable with it, so they do not inherit its Watt unit. Only the genuine specialisations inherit: Active Power picks up Watt from Electric Power, and Reactive Power picks up Volt-Amp Reactive from Non-active Power.

Please note that the figure is a simplified example. Indeed, if you, the reader, feel that an applicable unit is missing, please contact us by registering a [GitHub Issue](https://github.com/qudt/qudt-public-repo/issues).

Using the above algorithm, the values for qudt:applicableUnit are inferred and asserted in the Quantity Kind graph.

The use of the applicableUnit property in a query is straightforward. Here's a simple example:

```
SELECT ?unit
WHERE {
quantitykind:ElectricPower qudt:applicableUnit ?unit.
}
```

## 5. Using the OWL schema instead of the SHACL schema

One powerful aspect of the QUDT architecture is that you can use the vocabularies with either the OWL QUDT schema or with the SHACL QUDT schema. This is because the vocabularies are simply RDF graphs. If you want to use the OWL schema and not the SHACL schema for QUDT, you will need to change the import statement within schema/SCHEMA-FACADE_QUDT.ttl (Graph URI is http://qudt.org/"version"/schema/facade/qudt) from 

```
  owl:imports <http://qudt.org/<version>/schema/shacl/qudt> ;
```

to
```
  owl:imports <http://qudt.org/<version>/schema/qudt> ;
```

This file is part of the QUDT Release set, and can be found in the schema folder.

Note that if you are loading individual resolvable graphs on the web using owl:imports statements, the facade file on the web already contains this change, so it will load the OWL schemas.

Once you have made this change, you are back to running in an OWL world.
