# Equivalents: Measures, Units and Quantity Kinds

This page explains how QUDT models **equivalents**: chemical equivalents (eq, mEq/L,
meq/100 g), CO₂ equivalent, toxic equivalents (TEQ), International Units and similar measures.
It sets out the position QUDT adopted in October 2026, the reasoning behind it, and
what it means for anyone proposing new equivalent quantity kinds or units.

It builds on [Commensurability, Composition, Semantics and Context](https://github.com/qudt/qudt-public-repo/wiki/Commensurability-Composition-Semantics-and-Context),
which explains the three layers QUDT uses to decide whether two values can be compared or
converted. Read that page first if `qudt:specializationOf` and `qudt:organizedUnder` are
unfamiliar.

## 1. What an equivalent is

An equivalent quantity is an ordinary amount (moles, or mass) of a **stated reference
entity**, rather than of the substance actually measured:

- 1 eq ([unit:EQ](https://qudt.org/vocab/unit/EQ)) is one mole of a reactive unit; these often are ionic species, but having a charge is not a prerequisite. The exact definition of an equivalent depends on the reaction of interest.
- 1 kg ([unit:KiloGM](https://qudt.org/vocab/unit/KiloGM)) CO₂e is the mass of a defined chemical mixture that has an equivalent global warming effect as 1 kg of carbon dioxide.
- 1 ng ([unit:NanoGM](https://qudt.org/vocab/unit/NanoGM)) TEQ is the mass of a chemical mixture that has an equivalent toxicity as 1 ng of 2,3,7,8-tetrachlorodibenzo-p-dioxin (2,3,7,8-TCDD).

The number that turns an equivalent into the plain quantity of the measured substance depends
on that substance:

| Measure | Unit | Reference entity | Factor that relates it to the measured substance |
|---|---|---|---|
| Chemical equivalent | eq ([unit:EQ](https://qudt.org/vocab/unit/EQ)) | a mole of reactive unit | different for each reaction |
| Amount of biologically active substance | IU ([unit:IU](https://qudt.org/vocab/unit/IU)) | a reference preparation | the biological activity of the substance relative to that preparation |
| Amount of osmotically active entities | osm ([unit:OSM](https://qudt.org/vocab/unit/OSM)) | a mole of osmotically active entities | the number of particles the solute dissociates into, corrected by its osmotic coefficient |
| CO₂ equivalent | none: ordinary mass units such as kg ([unit:KiloGM](https://qudt.org/vocab/unit/KiloGM)) and t ([unit:TONNE](https://qudt.org/vocab/unit/TONNE)) | CO₂ | global-warming potential (GWP) of the gas, for a chosen time horizon and assessment |
| Toxic equivalent (TEQ) | none: ordinary mass units such as ng ([unit:NanoGM](https://qudt.org/vocab/unit/NanoGM)) | 2,3,7,8-TCDD | toxic equivalency factor (TEF) of each congener, from a chosen TEF scheme |

None of these factors is a property of a unit or of a dimension. Each is a property of the
substance measured, and often of a convention chosen by the person reporting it (which GWP
assessment, which TEF scheme, which extraction method).

## 2. The rule

> **The factor that converts an equivalent to its plain counterpart belongs to the measured
> quantity, not to the unit or the dimension.**

No unit and no dimension vector can carry the charge number of calcium or the GWP of
methane, so QUDT never attempts or claims to do so. This is the same principle QUDT already follows for
molar masses: substance-specific data comes from outside QUDT (for example from ChEBI), as
agreed in [issue #494](https://github.com/qudt/qudt-public-repo/issues/494).

The rule has three consequences.

### 2.1 Equivalent quantity kinds are `organizedUnder` their plain counterpart

Every equivalent quantity kind is `qudt:organizedUnder` its plain counterpart, never
`qudt:specializationOf` it.

`qudt:organizedUnder` files the equivalent kind under the plain kind for navigation, so
someone browsing `quantitykind:Concentration` finds `quantitykind:EquivalentConcentration` pointing to it.
It **declines to assert** commensurability. It does not deny that the two can be related;
it states that QUDT alone cannot supply the factor.

`qudt:specializationOf` is not appropriate to relate an equivalent kind to a reference kind, because the chemical reaction determines our definition of equivalency. Consider the reaction between equivalent volumes of $1\ \textrm{M}$ aqueous solutions of calcium hydroxide and sulfuric acid:

$\textrm{Ca}(\textrm{OH})_{2}(aq) + \textrm{H}_2\textrm{SO}_4(aq) \longrightarrow
\textrm{CaSO}_4(aq) + 2\textrm{H}_2\textrm{O}$

*Normality* is defined as the number of reactive equivalents per liter of solution (`unit:EQ-PER-L`). As an acid-base reaction, each solution is $2\ \textrm{N}$ since there are two equivalents of $\textrm{OH}^-$ per $\textrm{Ca}(\textrm{OH})_{2}$ and two equivalents of $\textrm{H}^+$ per $\textrm{H}_2\textrm{SO}_4$. As a double replacement reaction, each solution is $1\ \textrm{N}$ since there is one equivalent each of $\textrm{Ca}^{2+}$ and ${\textrm{SO}_4}^{2-}$.

The situation with redox (reduction-oxidation) reactions is substantially more complicated. Potassium permanganate $(\textrm{KMnO}_4)$ is a powerful oxidixing agent; under basic conditions, it is reduced to the insoluble $\textrm{Mn}^{4+}$ species $\textrm{MnO}_2$. Under acidic conditions the manganese dioxide remains soluble and is further reduced to $\textrm{Mn}^{2+}(aq)$. A solution of $\textrm{KMnO}_4$ has different equivalencies depending on the reaction conditions; when basic, the normality is $3\times$ the concentration; when acidic, it is $5\times$. This is the problem reported in [issue #1485](https://github.com/qudt/qudt-public-repo/issues/1485).


(Ref. [Reactions of KMnO4](https://chem.libretexts.org/Bookshelves/Organic_Chemistry/Supplemental_Modules_(Organic_Chemistry)/Reactions/Oxidation_and_Reduction_Reactions/Oxidation_of_Organic_Molecules_by_KMnO4))

The same reasoning keeps equivalent kinds apart from **each other**. If `CO2Equivalent` and a
toxic-equivalent kind were both `specializationOf MassEquivalent`, a kilogram of CO₂e would
be declared interchangeable with a kilogram of TEQ.

Within an equivalent kind, `qudt:specializationOf` is still the right relation for a
narrower kind that counts the same reference kind: `quantitykind:ReactiveCharge` is
`specializationOf quantitykind:MolarEquivalent`, and `quantitykind:CationExchangeCapacity` is
`specializationOf quantitykind:ReactiveChargePerMass`.

| Equivalent quantity kind | Dimension | Relation | Plain counterpart |
|---|---|---|---|
| `quantitykind:MolarEquivalent` | `A` | `organizedUnder` | `AmountOfSubstance` |
| `quantitykind:EquivalentConcentration` | `A L⁻³` | `organizedUnder` | `Concentration` |
| `quantitykind:ReactiveChargePerMass` | `A M⁻¹` | `organizedUnder` | `AmountOfSubstancePerMass` |
| `quantitykind:MassEquivalent` | `M` | `organizedUnder` | `Mass` |
| `quantitykind:CO2Equivalent` | `M` | `organizedUnder` | `MassEquivalent` |
| `quantitykind:AmountOfBiologicallyActiveSubstance` | `M` | `organizedUnder` | `MassEquivalent` |
| `quantitykind:AmountOfBiologicallyActiveSubstancePerMass` | `D` | `organizedUnder` | `MassFraction` |
| `quantitykind:PlasmaLevel`, `quantitykind:SerumLevel` | `M L⁻³` | `organizedUnder` | `MassConcentration` |
| `quantitykind:EquivalentDensity` | `M L⁻³` | `organizedUnder` | `Density` |
| `quantitykind:AmountOfOsmoticallyActiveEntities` | `A` | `organizedUnder` | `AmountOfSubstance` |
| `quantitykind:OsmoticConcentration` | `A L⁻³` | `organizedUnder` | `AmountOfSubstanceConcentration` |
| `quantitykind:Osmolality` | `A M⁻¹` | `organizedUnder` | `MolalityOfSolute` |

> **Status of the data.** As of release 3.5.3 every row follows this table. The last rows
> were brought into line by [#1555](https://github.com/qudt/qudt-public-repo/pull/1555)
> (mass branch, `ReactiveChargePerMass`), [#1556](https://github.com/qudt/qudt-public-repo/pull/1556)
> (IU per mass) and [#1557](https://github.com/qudt/qudt-public-repo/pull/1557) (osmoles).

One practical consequence: a quantity kind that is `organizedUnder` another inherits none of
its parent's applicable units (see
[applicableUnit is a different axis entirely](https://github.com/qudt/qudt-public-repo/wiki/Commensurability-Composition-Semantics-and-Context#applicableunit-is-a-different-axis-entirely)).
Each equivalent kind therefore needs its own `qudt:unitForQuantityKind` links from the units it
is actually reported in. `CO2Equivalent`, for example, is reported in `unit:KiloGM` and
`unit:TONNE`.

### 2.2 Ordinary units always work; dedicated equivalent units are limited

The ordinary unit together with the equivalent quantity kind is always a complete and
correct way to report an equivalent. QUDT adds a dedicated equivalent unit in two cases only.

**When an outside standard defines the equivalent as a unit.** UCUM defines `eq` and `osm`
as named, prefixable units, each equal to 1 mol. So `unit:EQ` and its prefixed and compound
forms (`unit:MilliEQ-PER-L`, `unit:MilliEQ-PER-HectoGM`, …) are defined QUDT units, with
`qudt:conversionMultiplier 1.0` for `unit:EQ`.

**As a contextual alias for a community's term of practice.** Where the equivalent is only a
**label on an ordinary unit**, the ordinary unit with the equivalent quantity kind is the
primary way to report it:

| Reported as | QUDT unit | QUDT quantity kind |
|---|---|---|
| kg CO₂e | `unit:KiloGM` | `quantitykind:CO2Equivalent` |
| t CO₂e | `unit:TONNE` | `quantitykind:CO2Equivalent` |
| ng TEQ | `unit:NanoGM` | `quantitykind:ToxicEquivalent` |
| mEq/L | `unit:MilliEQ-PER-L` | `quantitykind:EquivalentConcentration` |

UCUM makes the same distinction. It writes toxic equivalents as `g{TEQ}`: the curly braces
mark an annotation, which UCUM ignores when converting. TEQ is a label on grams, not a unit,
and reporting practice reflects this: people write "ng TEQ", never "nTEQ".

A community that reports in its own labelled form may also request an alias for it, defined
as a `qudt:ContextualUnit` as described on the
[Contextual Units](https://github.com/qudt/qudt-public-repo/wiki/ContextualUnits) page,
in the same way as `unit:GM_Carbon`. Such an alias:

- is named after the ordinary unit with the label as a qualifier, for example
  `unit:NanoGM_TEQ` for "ng TEQ", because practice puts the prefix on the ordinary unit;
- has `skos:broader` pointing at the ordinary unit (`unit:NanoGM`) and the same
  `qudt:conversionMultiplier`;
- is a `qudt:unitForQuantityKind` of the equivalent quantity kind only, not of the plain
  kind, so that it cannot be used to report a plain mass;
- has a UCUM code that carries the label as an annotation, such as `ng{TEQ}`.

An alias is a convenience for its community, never the only way to express the quantity:
the ordinary unit with the equivalent quantity kind must keep working. As with any
contextual unit, a compound unit built from an alias (such as `unit:MilliGM_TEQ-PER-YR`) is a
contextual unit too.

This boundary also answers the long-standing concern that equivalent units would multiply
across every prefix and dimension. Labels on ordinary units never become standalone units,
and aliases are added only when a community requests them.

### 2.3 Within an equivalent kind, units convert normally

Units that count the same reference entity convert by their multipliers, exactly like any
other units:

- mEq/L (unit:MilliEQ-PER-L) to Eq/L (unit:EQ-PER-L): ×0.001.
- meq/100 g (unit:MilliEQ-PER-HectoGM) to cmol(+)/kg (unit:CentiMOL-PER-KiloGM): ×1. Both count moles of reactive charge per mass, which is why
  soil scientists use them interchangeably.

Only the step **out** of the equivalent kind, to the plain quantity of a particular
substance, needs outside information.

## 3. Where the factor lives: the `qudt:Quantity`

The [Commensurability page](https://github.com/qudt/qudt-public-repo/wiki/Commensurability-Composition-Semantics-and-Context#3-context-commensurability-of-qudtquantity-instances)
explains that a `qudt:Quantity`, the valued instance, is what binds a unit to a quantity kind
in a real measurement. Equivalents push that one step further: the quantity is also the only
place where the conversion factor can be known, because only the quantity knows what was
measured.

QUDT does **not** define a property for describing that context. QUDT considered such a property
and decided against it:

- The context is open-ended. It might be a charge number, a GWP assessment and time horizon,
  a TEF scheme and congener profile, a soil extraction method, a blend composition, or
  something not yet thought of. QUDT could not govern a library of contexts that grows
  without limit.
- Most of these contexts are not, today, identified by machine-readable, resolvable URIs that
  QUDT could point to.

Data publishers who need to record the context should do so with their own vocabulary, or
with a domain vocabulary that defines it. For example:

```turtle
@prefix qudt:         <http://qudt.org/schema/qudt/> .
@prefix quantitykind: <http://qudt.org/vocab/quantitykind/> .
@prefix unit:         <http://qudt.org/vocab/unit/> .
@prefix xsd:          <http://www.w3.org/2001/XMLSchema#> .
@prefix ex:           <http://example.org/lab#> .

# Serum calcium reported in milliequivalents per litre.
# The analyte and its charge number are the lab's own data, not QUDT's.
ex:serumCalcium
    a qudt:Quantity ;
    qudt:hasQuantityKind quantitykind:EquivalentConcentration ;
    qudt:hasUnit unit:MilliEQ-PER-L ;
    qudt:value 5.0 ;
    ex:analyte ex:CalciumIon ;
    ex:chargeNumber 2 .
```

With that information, software can convert 5.0 mEq/L to 2.5 mmol/L. Without it, the
correct answer is "QUDT cannot tell you", and QUDT's relations say exactly that.

## 4. Why equivalents get their own quantity kinds

A mole of oxygen atoms and a mole of O₂ molecules also count different entities, yet QUDT
treats both as `AmountOfSubstance`. Why are equivalents different?

The test, the same one that keeps gray and sievert apart despite a shared dimension, is
whether **an outside standard separates them**. UCUM defines `eq` as a unit in its own right
and notes that its meaning depends on the reaction or ionic state. Clinical chemistry, soil
science and greenhouse-gas accounting all report equivalents as a distinct measure. Nobody
reports "moles of O₂" as a distinct measure from "moles of O".

## 5. Proposing a new equivalent

When proposing a new equivalent quantity kind or unit, check it against the rule:

1. **Is it an equivalent?** Does converting it to a plain quantity need a factor that depends
   on the substance or on a chosen convention? If so, it is an equivalent.
2. **Quantity kind.** Make it `qudt:organizedUnder` its plain counterpart, or under the
   appropriate equivalent kind (for example a mass-based equivalent under
   `quantitykind:MassEquivalent`). Do not use `qudt:specializationOf` unless it is a narrower
   kind counting the *same* reference equivalent entity as its parent.
3. **Units.** Attach the ordinary units it is reported in with `qudt:unitForQuantityKind`. Propose a new unit only if an outside standard such as UCUM
   defines the equivalent as a unit. A UCUM code with a curly-brace annotation, such as
   `g{TEQ}`, means the equivalent is a label and the unit is the ordinary one; if your
   community reports in that labelled form, you may also propose a contextual alias for it,
   as described in §2.2.
4. **Factors.** Do not put the conversion factor into `qudt:conversionMultiplier`, the
   dimension vector, or the quantity kind. Describe in `dcterms:description` what the factor
   depends on, so users know what context they must supply.

For example, toxic equivalents are modelled as `quantitykind:ToxicEquivalent`,
`organizedUnder quantitykind:MassEquivalent`, reported in `unit:GM`, `unit:MilliGM`,
`unit:MicroGM`, `unit:NanoGM`, `unit:PicoGM` and so on. Contextual aliases such as
`unit:NanoGM_TEQ` can be added if the community that reports TEQ asks for them.

## 6. Questions considered and not adopted

**A QUDT property linking a quantity to its context.** Discussed in §3. Not adopted, because
the contexts are open-ended and not generally available as resolvable identifiers.

**A subclass `qudt:EquivalentQuantityKind`.** The idea was to type all equivalent kinds with a
dedicated subclass of `qudt:QuantityKind`. Not adopted for now, because no property has been
identified that such instances would have and other quantity kinds would not. The
`organizedUnder` link and the description already carry what is distinctive about them. The
idea can be revisited if such a property emerges.

**Making equivalent kinds `specializationOf` their plain counterparts.** Since 1 eq is exactly
1 mol of charge, this is tempting. Not adopted, because it would reinstate the mEq/L = mmol/L
conversion that [issue #1485](https://github.com/qudt/qudt-public-repo/issues/1485) reported
as wrong for divalent ions.

**Still open.** Quantity kinds that fix the factor, such as a divalent equivalent
concentration with *z* = 2, could honestly be `specializationOf` the plain kind, because the
factor would then be a constant. This, and a general way to mark a conversion as depending
on an external parameter, remain open (see the open modelling question in
[§4 of the Commensurability page](https://github.com/qudt/qudt-public-repo/wiki/Commensurability-Composition-Semantics-and-Context#4-worked-example-equivalents-chemistry)).
Osmoles have the same structure as equivalents and are being aligned with this position in
[#1557](https://github.com/qudt/qudt-public-repo/pull/1557).

## Summary

| Question | Answer |
|---|---|
| Where does the factor (z, GWP, TEF, …) live? | In the measured `qudt:Quantity`, supplied by the data publisher. Never in a unit or dimension. |
| How is an equivalent kind related to its plain kind? | `qudt:organizedUnder`: filed for navigation, no commensurability claimed. |
| How are two different equivalent kinds related? | Not guaranteed commensurable with each other. |
| When does an equivalent get its own unit? | When an outside standard (e.g. UCUM `eq`, `osm`) defines it as a unit. A label on an ordinary unit may also get a contextual alias (e.g. `unit:NanoGM_TEQ`) on request. |
| What unit is used otherwise? | The ordinary unit (kg, t, ng, …) with the equivalent quantity kind. This always works, with or without an alias. |
| Do units within one equivalent kind convert? | Yes, by multiplier, like any other units. |

See also: [Commensurability, Composition, Semantics and Context](https://github.com/qudt/qudt-public-repo/wiki/Commensurability-Composition-Semantics-and-Context);
discussion [#1553](https://github.com/qudt/qudt-public-repo/discussions/1553);
[issue #250](https://github.com/qudt/qudt-public-repo/issues/250);
[issue #1485](https://github.com/qudt/qudt-public-repo/issues/1485).
