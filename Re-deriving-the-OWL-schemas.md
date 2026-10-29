If your pull request changes a schema file and the CI Build fails with

```
The committed OWL schemas differ from a fresh derivation from the SHACL schemas.
```

then the OWL schemas need re-deriving. The three OWL schemas (`SCHEMA_QUDT.ttl`, `SCHEMA_QUDT-DATATYPE.ttl` and `SCHEMA_QUDT-COORDINATES.ttl` in `src/main/rdf/schema/`) are generated from the SHACL schemas in `src/main/rdf/schema/shacl/`, so they must be regenerated whenever a SHACL schema changes.

This check runs only on pull requests that change a file in `src/main/rdf/schema/`, `src/build/schema-derivation-config/`, `pom.xml` or `.github/workflows/maven.yml`. If your pull request changes none of these, you will never see it.

## Without Maven: use the Action in your fork

1. Go to the GitHub website for your fork.
2. Make sure your fork's `main` branch is up to date with QUDT's: if GitHub says it is behind `qudt/qudt-public-repo:main`, click **Sync fork**. GitHub offers an Action only once it is on your fork's `main` branch.
3. Select the **Actions** tab, then the **Re-derive OWL schemas** workflow. (If you see no workflows at all, first [enable Actions on your fork](./GoodGitPractices#one-time-setup-enable-actions-on-your-fork).)
4. Click **Run workflow** on the right. Leave **Use workflow from** set to `main`, type the name of your pull request's branch into **Branch to re-derive and commit to**, and click the green **Run workflow** button.
5. The workflow re-derives the three OWL schemas and commits them to your branch. (If you want the changed files locally, run `git pull` on your machine.)
6. A commit made by an Action does not start the CI Build again. Close and reopen your pull request, or push another commit, to re-run it.

## With Maven installed

Run the three derive commands listed under OWL SCHEMA DERIVATION at the top of `pom.xml`:

```
mvn -Powl-schema-derive antrun:run@derive-owl-schema
mvn -Powl-datatypes-derive antrun:run@derive-owl-datatypes-schema
mvn -Powl-coordinates-derive antrun:run@derive-owl-coordinates-schema
```

Then commit the changed files under `src/main/rdf/schema/` and push.

Maintainers can run the same Action in the QUDT repository itself, on any branch except `main`.
