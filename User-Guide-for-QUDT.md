This guide attempts to explain how the QUDT model should be used.

Please refer to the diagram for the key QUDT classes.
![QUDT core classes](https://github.com/qudt/qudt-public-repo/wiki/Quantity_Triad_Pattern.png)

## Simple use case
Let's suppose you have a smart thermostat and it generates a digital signal for the temperature setting in degrees Fahrenheit. You could name the QUDT Quantity something like wiki-examples:MyThermostatSetting. The Quantity instance is yours - you can name it whatever you want. It establishes the context of the number you are storing. For the simple case, the Quantity instance has a property qudt:value, which you could assign a value of 72. The Quantity instance also points to an instance of qudt:QuantityKind called quantitykind:Temperature and an instance of qudt:Unit called unit:DEG_F. 

Here's the Turtle source code for this:

    wiki-examples:MyThermostatSetting
    rdf:type qudt:Quantity ;
    qudt:hasQuantityKind quantitykind:Temperature ;
    qudt:unit unit:DEG_F ;
    qudt:value "72"^^qudt:valueUnion ;
    .

