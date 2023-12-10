## What does this do for you?
Sometimes the variables supplied by a UPS aren't in the format you would like to display on apps such as HomePage. For example the _runtime_ parameter is expressed in seconds which, particularly during a stressful situation like an outage, is time consuming to convert in your head.

Reworking the variables in NUTCase takes data from one variable and creates a new variable with a changed value in the output JSON. 

For example, the variable provided by the UPS might be `battery.runtime` with a value of `1325`. If we ask NUTCase to rework this then a new variable called `nutcase.battery.runtime` can be created in a format that is more human readable such as: `22Min 05Sec` or `0:22:05` etc. This is an example of the `style: time` reworking.

When listing rework operations remember to check the [Configuration file format](https://github.com/ArthurMitchell42/nutcase/wiki/The-Configuration-File) and have one rework declaration followed by all the operations you require:

```yaml
rework:
  - from: .....
    to: .....
    style: .....
    control: .....
  - from: .....
    to: .....
    style: .....
    control: .....
```

## Where does the reworked data appear?
The new variables are delivered in the requested JSON along side the standard UPS variables:

![Reworked vars](https://github.com/ArthurMitchell42/nutcase/blob/6f98bcba24782c9caf50646c781feee2be8d57a6/resources/json_reworked_vars.jpg)

While you can name the new variable to anything you like I generally suggest starting it with a common prefix such as `nutcase.` so that they stand out.

## What transforms are supported?
Here is a list of the reworking transforms with an explanation of each:

### Time
**Usage:** `style: time`
This takes any variable from the UPS that returns an integer representing a number of seconds and transforms it using the options given by the [Python time.strftime function](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes)

This rework is particularly useful in turning the battery runtime in to a more human readable format.

Syntax:
```yaml
rework:
  - from: battery.runtime
    to: nutcase.battery.runtime
    style: time
    control: "%Mm %Ss"
```

Examples of the `control` string and the resulting output are: 

| control | Displayed |
| ------- | --------- |
| "%Mm %Ss"  | 07m 05s  |
| "%H:%M:%S" | 00:22:05 |
| "%-M:%S"   | 7m 05s   |

See the Python library documentation for the possibilities.

### Simple Enumeration
**Usage:** `style: simple-enum`


### Composite Enumeration
**Usage:** `style: comp-enum`

### Ratio
**Usage:** `style: ratio`

This rework takes two variable values, a nominal value which would represent the normal maximum of a value and a percentage, such as the percent current load, and produces an integer product of the two. In the example below, if the `ups.realpower.nominal` is 500 and the `ups.load` is 20 (representing the output current being 20% of the device capacity) then the new variable created `nutcase.ups.load.watts` would be 100. This represents 20% of the nominal capacity, or 100W.

```yaml
rework:
  - from: ups.load
    to: nutcase.ups.load.watts
    style: ratio
    control: ups.realpower.nominal
```

