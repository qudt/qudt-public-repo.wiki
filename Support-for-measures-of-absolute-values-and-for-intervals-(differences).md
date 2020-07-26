A common error is to confuse the conversion of absolute measurements from interval measurements. For example, a temperature of 32 degrees Fahrenheit is equal to 0 degrees Celsius. But a temperature _difference_ of 32 degrees Fahrenheit equals a temperature _difference_ of 17.8 degrees Celsius.

### Converting units on Linear Scales

#### Converting absolute values

Most scales are linear, described by

<img src="https://render.githubusercontent.com/render/math?math=y = ax %2B b">

>
...where <img src="https://render.githubusercontent.com/render/math?math=a"> is the slope, <img src="https://render.githubusercontent.com/render/math?math=x"> is the phenomenon being measured, and <img src="https://render.githubusercontent.com/render/math?math=b"> is the offset.
(Also, most scales have a zero offset (Celsius and Fahrenheit being exceptions)).

Since QUDT is describing everything relative to SI units, for a given SI unit <img src="https://render.githubusercontent.com/render/math?math=a"> is set to <img src="https://render.githubusercontent.com/render/math?math=1"> and <img src="https://render.githubusercontent.com/render/math?math=b"> is set to zero offset, so that 

<img src="https://render.githubusercontent.com/render/math?math=\text{SI unit} = x">

>
To convert an arbitrary unit <img src="https://render.githubusercontent.com/render/math?math=y"> into the SI unit, therefore, we have:

<img src="https://render.githubusercontent.com/render/math?math=y = ax %2B b">

>
<img src="https://render.githubusercontent.com/render/math?math=y = a \cdot \text{SI unit} %2B b">

>
so

<img src="https://render.githubusercontent.com/render/math?math=\text{SI unit} = \frac{y - b}{a}">

>
In QUDT, we define

<img src="https://render.githubusercontent.com/render/math?math=\text{Conversion offset} = -b \equiv{CO}">

>
and

>
<img src="https://render.githubusercontent.com/render/math?math=\text{Conversion multiplier} = \frac{1}{a} \equiv{CM}">

so

<img src="https://render.githubusercontent.com/render/math?math=\text{SI unit} = {(y %2B {CO}_{y})}  \cdot {CM}_y">

>
To convert unit <img src="https://render.githubusercontent.com/render/math?math=y"> into unit <img src="https://render.githubusercontent.com/render/math?math=z"> therefore:

<img src="https://render.githubusercontent.com/render/math?math=z = a \cdot \text{SI unit} %2B b">

>
<img src="https://render.githubusercontent.com/render/math?math=z = \frac{SI unit}{CM_z} - CO_{z}">

>
<img src="https://render.githubusercontent.com/render/math?math=z(y) = \frac{{(y %2B CO_{y})}  \cdot CM_y}{CM_z} - CO_{z}">

#### Converting interval values
For *intervals* of a unit, we are talking about <img src="https://render.githubusercontent.com/render/math?math=\delta y">, the incremental change of y, which is really the slope, or the first derivative of <img src="https://render.githubusercontent.com/render/math?math=y">. If the scale of the unit is *linear*, then the slope is a constant regardless of the value, and is equal to <img src="https://render.githubusercontent.com/render/math?math=a">, or <img src="https://render.githubusercontent.com/render/math?math=\frac{1}{CM_y}">.

This is why converting intervals becomes simpler for linear scales. The offsets disappear when you take the derivative:

<img src="https://render.githubusercontent.com/render/math?math=\delta z = \frac{{(\delta y)}  \cdot CM_y}{CM_z}">

or

<img src="https://render.githubusercontent.com/render/math?math=\frac{\delta z}{\delta y} = \frac{CM_y}{CM_z}">

>
What does this mean for our ontology?

We need to be able to state whether a Quantity is a delta value or an absolute value. Or better, the user needs to say if they are dealing with a delta(Quantity), because in that case conversions use the equation for <img src="https://render.githubusercontent.com/render/math?math=\frac{\delta z}{\delta y}"> instead of the equation for <img src="https://render.githubusercontent.com/render/math?math=z(y)">.

To support this, the qudt:Quantity class has a property _qudt:isDeltaQuantity_. It is associated with the qudt:Quantity because the quantity describes the context of the measurment. _qudt:isDeltaQuantity_ is a boolean property to record whether the measurement is an absolute value of the Quantity instance, or a delta (or difference) value. Setting _isDeltaQuantity_ to "true" means the measurement is an interval. _isDeltaQuantity_ set to "false" means the measurement is an absolute value. An application can then take the appropriate action, such as in unit conversion, etc.

It should be noted that in these cases, the unit is still the same unit on the same scale. There is nothing special about the _unit_.





#### Logarithmic scales

The slope is not a constant for logarithmic or other nonlinear scales. Rather, if for example

<img src="https://render.githubusercontent.com/render/math?math=y = a  \cdot \log_10 x %2B b">

>
then

>
<img src="https://render.githubusercontent.com/render/math?math=\frac{\delta y}{\delta x} = \frac{a}{x \ln (10)}">

>
so the slope depends on the value of <img src="https://render.githubusercontent.com/render/math?math=x">. This is why unit conversion is not as simple for nonlinear scales. Add to this the complexity that many nonlinear scales, such as the so-called "Richter Scale" is not a simple logarithmic function, but rather a combination of dispacement of the earth and distance from the epicenter. So it becomes questionable whether unit conversion in such a case even makes sense.
