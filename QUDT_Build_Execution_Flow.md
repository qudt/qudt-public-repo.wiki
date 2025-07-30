# Build Execution Flow (QUDT `pom.xml`)

This outlines the major steps executed when running `mvn install` in the QUDT build. Each step aligns with a Maven phase or an explicit plugin execution.

## 📋 Summary of Execution Steps

1. **🧩 Define Build Properties**
   - Set project version, versioned IRI prefix, build date, and current year/month.

2. **🧼 Check RDF and Markdown Source Formatting**
   - Validate formatting of all `.ttl` and `.md` files using Spotless.

3. **🧪 Run SHACL Unit Tests**
   - Validate custom SHACL functions like `qfn:pow()` or `qfn:decimalToDouble()` via SPARQL assertions.

4. **📂 Copy RDF Source Files**
   - Copy RDF content from `src/main/rdf` into `target/dist` and `target/work` folders.

5. **📜 Preprocess SHACL Files**
   - Generate `infer.ttl` and `validate.ttl` for each SHACL aspect (e.g., factorUnits, dimensionVector, scalingOf).

6. **🔍 Validate RDF Sources**
   - Run SHACL validation on all `src/main/rdf/**` files against `SCHEMA_QUDT_NoOWL`.

7. **🏗 Execute Main Inference Pipeline**
   - This is the core processing phase, transforming and enriching QUDT data:
     - Add IEC IRIs
     - Infer `qudt:applicableUnit` for quantity kinds
     - Infer `qudt:hasFactorUnit`
     - Infer `qudt:scalingOf`
     - Copy `conversionMultiplier` from related units
     - Infer missing `qudt:hasDimensionVector`
     - Infer or fix `qudt:symbol`
     - Fix or round `qudt:conversionMultiplier` values
     - Generate `conversionMultiplierSN` values
     - Replace deprecated entities

8. **🔍 Validate Final Distribution Files**
   - Run SHACL validation over `target/dist/**` including final checks on factor units, `scalingOf`, and symbol conformance.

9. **📦 Generate All-in-One Files**
   - Combine vocab and schema graphs into:
     - `QUDT-all-in-one-SHACL.ttl`
     - `QUDT-all-in-one-OWL.ttl`

10. **🧽 Format Final Output**
    - Apply consistent formatting and replace placeholders (e.g., version strings) in `target/dist`.

11. **📁 Package Release ZIP (optional)**
    - If invoked with `-Pzip`, package final output into a distributable ZIP file.

---

## 🛠 Special Pipelines (Manual Invocation)

These are not run by default but can be invoked explicitly:

- `mvn rdfio:pipeline@inspect` – Diagnostic queries on vocab/schema files.
- `mvn rdfio:pipeline@fix-src` – Apply inferences and fixes to `src` based on current `target/dist`.
- `mvn spotless:apply@reformat-src` – Format source files after regeneration.
