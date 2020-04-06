This guide attempts to explain how the QUDT model should be used.

Please refer to the diagram for the key QUDT classes.
![QUDT core classes](https://github.com/qudt/qudt-public-repo/wiki/Quantity_Triad_Pattern.png)

## 1. Simple use case
Let's suppose you have a smart thermostat and it generates a digital signal for the temperature setting in degrees Fahrenheit. You could name the QUDT Quantity something like wiki-examples:MyThermostatSetting. The Quantity instance is yours - you can name it whatever you want. It establishes the context of the number you are storing. For the simple case, the Quantity instance has a property qudt:value, which you could assign a value of 72. The Quantity instance also points to an instance of qudt:Unit called unit:DEG_F. 

Here's the Turtle source code for this:

    wiki-examples:MyThermostatSetting
    rdf:type qudt:Quantity ;
    qudt:unit unit:DEG_F ;
    qudt:value "72"^^qudt:valueUnion ;
    .

## 2. A Quantity with multiple units
Let's say your smart thermostat is even smarter, and communicates in both Farenheit and Kelvin (the SI unit for temperature). Here's how we could store all that information. Keep in mind that the "concept" of the temperature setting is still a single concept, even when it has multiple values. So in this case, instead of using the built-in data property qudt:unit inside the qudt:Quantity class, we use the object property qudt:quantityValue that points to the class qudt:QuantityValue in the diagram above. There will be two instances of qudt:QuantityValue, one that points to the unit:DEG_F unit instance, and one that points to the unit:DEG_C unit instance. Here's the code:

    wiki-examples:MySmarterThermostatSetting
    a qudt:Quantity ;
    qudt:quantityValue wiki-examples:FarenheitSetting ;
    qudt:quantityValue wiki-examples:KelvinSetting ;
    .
    wiki-examples:FarenheitSetting
    a qudt:QuantityValue ;
    qudt:unit <http://qudt.org/vocab/unit/DEG_F> ;
    qudt:value "72"^^qudt:valueUnion ;
    .
    wiki-examples:KelvinSetting
    a qudt:QuantityValue ;
    qudt:unit <http://qudt.org/vocab/unit/K> ;
    qudt:value "295.37"^^qudt:valueUnion ;
    .


