This page describes how a developer can install QUDT in ways that support contributing new Units, QuantityKinds, or even community extensions. If you just want to use QUDT but not contribute additions, see [Installing QUDT for Consumers](https://github.com/qudt/qudt-public-repo/wiki/Installing-QUDT-for-Consumers).

As a contributor, you will need to submit changes and additions via a GitHub Pull Request from your fork to the QUDT repository. In addition, there are conventions on naming Units, QuantityKinds, etc. that are available on the [main wiki page](https://github.com/qudt/qudt-public-repo/wiki), listed as Submission Guides.

Also, it is helpful to know the imports closure for the individual graphs that comprise the QUDT schemas and vocabularies:
![image](https://github.com/qudt/qudt-public-repo/assets/1130189/3e452cd4-48dd-4b09-b927-d4b55f6016e2)

Note that the default schema is expressed in SHACL. You can change this to use the OWL schema if you prefer, as documented [here](https://github.com/qudt/qudt-public-repo/wiki/Advanced-User-Guide#5-using-the-shacl-schema-instead-of-the-owl-schema).

Building
--------

Note that the QUDT files stored on GitHub are the source files (in the src folder), which are different from the files to be used in your application. The distribution files (i.e. the release files) are built both locally using Maven (stored in the dist folder), and in GitHub as part of the Release publication process.

Detailed instructions on how to make contributions are [here](https://github.com/qudt/qudt-public-repo/wiki/GoodGitPractices).

