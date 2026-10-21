This document describes the required procedures to submit a conforming unit to an existing unit vocabulary file, as well as the required metadata for submitting a new unit vocabulary file (such as a new domain-specific vocabulary). 

**Important**: Please follow our [git best practices](./GoodGitPractices) to create a fork, and a branch on your fork in which to make your changes. The reason is that you will then be able to validate your changes using our CI/CD workflow, which is executed automatically when you create a Pull Request. For GitHub security reasons, executing this workflow is only possible within your own fork.

> If your unit is an equivalent (eq, CO₂e, TEQ, IU, osmole and the like), see [Equivalents: Measures, Units and Quantity Kinds](./Equivalents-Measures-Units-and-Quantity-Kinds) before proposing it.

[Adding a unit to an existing vocabulary file](./Unit%20Vocabulary%20Submission%20Guidelines#adding-a-unit-to-an-existing-vocabulary-file) (Recommended method)

- [Qname naming rules](./Unit%20Vocabulary%20Submission%20Guidelines#qname-naming-rules)
- [Required unit properties](./Unit%20Vocabulary%20Submission%20Guidelines#required-unit-properties)

--------------

## Adding a unit to an existing vocabulary file. (Recommended method)

To add a new unit to the existing vocabulary, code should be added either directly to the Units vocabulary file, vocab/unit/VOCAB_QUDT-UNITS-ALL-v2.1.ttl (preferred), or to a staging file in the /submissions folder (If there is uncertainty, please ask). Example entries are given below.
The following 6 rules apply:
### Qname naming rules

Of course, each qname must be unique in the unit: namespace.

* Rule 0: Use the common symbol in all UPPERCASE for the qname, if it does not conflict with an even more common use for that symbol.
```
      Example:
      unit:A for Ampere, and unit:ANGSTROM for Angstrom
```
* Rule 1: Underscore: concept qualifiers will be separated from the unit and other qualifiers with underscores. Also note that while units are always specified in UPPERCASE, qualifiers may be either UPPERCASE or TitleCase.
```
      Example:
      GAL_IMP means "Imperial Gallon"
```      
* Rule 2: Concept qualifier type ordering

* Rule 2.1: Dimensional qualifiers will be first to follow the unit. The default interpretation is mass.

```
      Example:
      LB_M is not required for pound of mass - just LB (however the explicit version, LB_M is also in the vocabulary, related to LB by qudt:exactMatch
      OZ_VOL for volume (but also see rule 2.4 about jurisdictions)
      LB_F for pound of force
```

   * Rule 2.2: Context qualifiers will follow Dimensional qualifiers, and defaults to empty. Note also that units with context qualifiers would normally be declared as instances of qudt:ContextualUnit as well as qudt:Unit. To learn more about contextual units, please see [ContextualUnits](./ContextualUnits).

```
      Example:
      GM_Carbon for grams of carbon
```
   * Rule 2.3: System qualifiers (e.g., _Metric, _Imperial, _SI) will follow Context qualifiers and defaults to _SI
```
      Example:
      TON_Metric for metric mass ton
```   
   * Rule 2.4: Jurisdiction qualifiers (e.g., _UK, _US, _IT) follow System qualifiers
```
      Example: TON_US for US mass ton
               OZ_VOL_US for U.S. liquid ounce
```   
   * Rule 2.5: Everything else is added to the end of the qualifier list, in alphabetical order, and defaults to empty

* Rule 3: Numeric multipliers/prefixes aren't normally separated from the unit. However, note the example shown in Rule 6. The prefixes supported are those found [here](https://www.qudt.org/doc/DOC_VOCAB-PREFIXES.html). Note that they are specified in TitleCase.

      Example:
      MilliSEC
      KiloGM

* Rule 4: Exponents (power)

Number directly after a unit denotes that unit raised to the power of the number (cannot be negative)

      Example:
      M3 means "Cubic Metre"

* Rule 5: Hyphens

    a) - separates units that should be multiplied together

    b) Units separated by hyphens should appear in alphabetical order as a general rule. This rule is, however, relaxed when the common usage of a term is not alphabetical (such as Newton-Metre, unit:N-M, instead of Metre-Newton, unit:M-N). This is done for ease of use.

    b) -PER- separates numerator units from denominator units
      
      Example:
      K-M-PER-W means "Kelvin * Metre / Watt"
      
    c) There can be only 1 -PER- per qname

    (For a discussion using a contributor's example, see [Issue #129](https://github.com/qudt/qudt-public-repo/issues/129))

* Rule 6: Order of Operations

The rules above should be applied (and interpreted) according to the following precedence:
1. Qualifiers
2. Multipliers/Prefixes
3. Exponents (power)
4. Hyphens
    
      Example:
      KiloM3 means (Kilometre)\**3, or cubic kilometres, not Kilo(M\**3), or 1000 cubic metres, because prefixes precede exponents.
      Thus, the conversionMultiplier to cubic metres is 10\**9 rather than 10\**3. To represent a unit defined as thousands of cubic metres, we would define a "pseudo unit" CubicM to be used only when in combination with a prefix. The URI would thus be KiloCubicM. (Currently, the only requested example of this is KiloCubicFT, meaning thousands of cubic feet).

### Required unit properties

The absolute minimum set of required properties are shown in the following example. Note that our Maven build process will auto-populate most of these triples when possible, as long as the unit URI and rdf:type is declared. See [this tutorial](https://github.com/qudt/qudt-public-repo/wiki/Creating-a-brand-new-unit-%E2%80%90-minimum-approach) for details.
```
unit:MilliM
  rdf:type qudt:Unit ;
  dcterms:description "The millimetre (International spelling as used by the International Bureau of Weights and Measures) or millimeter (American spelling) (SI unit symbol mm) is a unit of length in the metric system, equal to one thousandth of a metre, which is the SI base unit of length. It is equal to 1000 micrometres or 1000000 nanometres. A millimetre is equal to exactly 5/127 (approximately 0.039370) of an inch." ;
  qudt:conversionMultiplier 0.001 ;
  qudt:conversionMultiplierSN 1.0E-3 ;
  qudt:conversionOffset 0.0 ; # mandatory for interval scales only
  qudt:hasDimensionVector qkdv:A0E0L1I0M0H0T0D0 ;
  qudt:hasQuantityKind quantitykind:Length ; 
  rdfs:isDefinedBy <http://qudt.org/$$QUDT_VERSION$$/vocab/unit> ;
  rdfs:label "Millimetre"@en ;
.
```
In other words,

- `rdf:type` . qudt:Unit, and optionally any other qudt class names in the Unit class hierarchy
- `dcterms:description` . Some sort of description. (No language tags here, please, unlike rdfs:label, described below).
- `qudt:conversionMultiplier` . The multiplier to convert quantities using this unit to quantities using the SI unit for this quantity kind, expressed as an xsd:decimal
- `qudt:conversionMultiplierSN` . The multiplier expressed in scientific notation
- `qudt:conversionOffset` (optional) . The offset used to convert units for interval scales to the SI unit of this quantity kind
- `qudt:hasDimensionVector` . The dimension vector associated with this unit
- `qudt:hasQuantityKind` . The quantity kind(s) for this unit. They should all be of the same dimensionality. Also, see [appropriateUnit](https://github.com/qudt/qudt-public-repo/wiki/Advanced-User-Guide#4-finding-appropriate-units-for-a-quantitykind) for a description of the consequences of populating this property
- `rdfs:isDefinedBy` . The graph this unit is defined in (which by convention is uniquely associated with the containing file). Note the variable "$$QUDT_VERSION$$" in the graph URI that gets converted to a version number during the build process.
- `rdfs:label` . A human-readable ASCII label, with a language tag

### Conventions for rdfs:label
A few more comments regarding labeling conventions:
* Titlecase will be used (see, for example, https://titlecase.com/). From that site: 
> Title case basically means to capitalize every word with the exception of articles (a, an, the), coordinating conjunctions (and, or, but,...), and (short) prepositions (in, on, for, up,...).
* Note that we are using international spelling for labels, with the @en language tag. When the U.S. spelling differs, we add a second label instance with the @en-us tag, and additional label instances for each additional language.
* skos:altLabel with a language tag is appropriate for alternative ways of referring to that entity other than a direct translation of the label into another language, (e.g. unit:MilliIN has rdfs:label "Milli-inch"@en, skos:altLabel "mil"@en-us and skos:altLabel "thou"@en-gb.
* For units raised to some power, we use the terms "Square xyz", "Cubic xyz", "Quartic xyz"... rather that "xyz Squared"
* For reciprocal units, we use the term "Reciprocal xyz" rather than "Per xyz", e.g. "Reciprocal Hour". But note Rule 5 regarding the separation of numerator and denominator in compound units, using "-PER-"
* Case - In QUDT, Titlecase means that "per" will not be capitalized
  - Microgray
  - Picocoulomb
  - Becquerel Second per Cubic Metre
  - Erg per Gram Second
  - Gray per Second
  - Microradian 
  - Minute

* Plural vs. Singular - Everything will be singular
  - Millimole per Kilogram
  - Femtomole per Litre

* Abbreviations - Terms will be written out fully, with the abbreviation in parentheses. Note that we record the symbol explicitly using qudt:symbol, which may be different from the abbreviation.
  - British Thermal Unit (BTU)

* Parentheses - It is also worth noting that qualifiers (denoted with an underscore in the URI) normally appear in the label within parentheses.

* Hyphens - Just use Titlecase, but with a hyphen when it is commonly used in natural language
  - Astronomical Unit (AU)
  - Light-year
  - Atomic Number

These conventions are not perfect, nor are they comprehensive, underscoring the reason we have paid a lot of attention to removing ambiguity in naming URIs.

Finally, since assigning these labels doesn't easily lend itself to automation, we look to you, the open source community, to help us with crowd-sourced fixes! We encourage you to submit pull requests!

### Additional Properties

There are additional recommended properties, shown in this excerpt for the Metre. Please note that the value of qudt:symbol should be expressed in Unicode.
```
unit:M
  a qudt:Unit ;
  qudt:applicableSystem sou:SI ;
  qudt:dbpediaMatch "http://dbpedia.org/resource/Metre"^^xsd:anyURI ;
  qudt:iec61360Code "0112/2///62720#UAA726" ;
  qudt:informativeReference "http://en.wikipedia.org/wiki/Metre?oldid=495145797"^^xsd:anyURI ;
  qudt:plainTextDescription "The metric and SI base unit of distance.  The 17th General Conference on Weights and Measures in 1983 defined the metre as that distance that makes the speed of light in a vacuum equal to exactly 299 792 458 metres per second. The speed of light in a vacuum, $c$, is one of the fundamental constants of nature. The metre is equal to approximately 1.093 613 3 yards, 3.280 840 feet, or 39.370 079 inches." ;
  qudt:symbol "m" ;
  qudt:ucumCode "m"^^qudt:UCUMcs ;
  qudt:udunitsCode "m" ;
  qudt:uneceCommonCode "MTR" ;
  qudt:wikidataMatch <http://www.wikidata.org/entity/Q11573> ;
.
```
#### Synonyms

Sometimes units with different common names are really the same in magnitude and dimension, but there is not agreement on which is the "main" name. AMU (Atomic Mass Unit) and Da (Dalton) are examples. In these cases, rather than populating a skos:altLabel relation, it might be more appropriate to define both units, with each one pointing to the other using qudt:exactMatch.

#### Final note

All possible properties that could be included can be found in the QUDT Schema file https://github.com/qudt/qudt-public-repo/blob/main/src/main/rdf/schema/SCHEMA_QUDT.ttl for OWL, or https://github.com/qudt/qudt-public-repo/blob/main/src/main/rdf/schema/shacl/SCHEMA_QUDT_NoOWL.ttl for SHACL. These files can also be found on the [QUDT website catalog](https://www.qudt.org/catalog/qudt-catalog.html).

Once your new vocabulary file has been created, you should submit a pull request as documented in our [Git Best Practices.](./GoodGitPractices)

(File last modified 2025-10-23 by Steve Ray)

