## Connecting your application to the QUDT ontology

The controlled vocabularies for units, quantity kinds, quantities, and quantity kind dimension vectors provide a rich set of terms to use in many settings. However, the terms are all instances of those classes. How do you actually create and connect your own measurements and other numerical information to the model?

The answer is to use a subClass of the qudt:Quantity class called qudt:ExtrinsicQuantity. This class is there so that your application can make instances for whatever purpose. Here is a more complete example than the one in the [Introductory User Guide](https://github.com/qudt/qudt-public-repo/wiki/User-Guide-for-QUDT).

You are building a schedule for your thermostat settings. You want a daytime setting and a nighttime setting. Here's the code for the instances, and a diagram:





## Customizing the QUDT ontology

Some users have expressed a desire to tweak the behavior of the QUDT ontology. To support this, we have built an extension mechanism that works as follows:
* The QUDT schema graph imports an extensions import graph (base URI http://qudt.org/2.1/schema/extensions/imports) located in the schema/extensions/imports.ttl file. In the normal release, this file does nothing.
* In the same folder, there are additional files that modify the behavior of any QUDT classes by asserting additional triples. One such file is schema/extensions/skos.ttl (base URI http://qudt.org/2.1/schema/extensions/skos) that declares the qudt:Concept class to be an rdfs:subClassOf skos:Concept, plus other skos-related assertions.
* To use any extensions in your own application, simply import the desired extension files into your local copy of imports.ttl.
* If you would like to have any other extensions available to the broader community, please submit a pull request with your new extensions file in the extensions folder. Please choose an intuitive file name and base URI. You can use the skos.ttl file as a template.

