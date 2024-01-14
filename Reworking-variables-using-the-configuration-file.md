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

See the  [Python library](https://docs.python.org/3/library/time.html#time.strftime) documentation for the possibilities.

### Simple Enumeration
**Usage:** `style: simple-enum`

This takes a variable string value and matches it from a list. It then substitutes the first matched value in to a new variable. 

This provides a simple way to take things like status codes such as `OL` `OB` & `LB` and change them in to a human readable format.

An example of this rework is:

```yaml
  - from: ups.status
    to: nutcase.ups.status
    style: simple-enum
    control: 
      from: [ "OL", "OB", "LB", "CHRG", "RB", "FSD", "BYPASS", "SD", "CP", "BOOST", "OFF" ]
      to: [ "On-Line", "On-Bat", "Low-Bat", "Charging", "Replace-Bat", "Force-Shutdown", "Bypass", "Shutdown", "On-Line", "Boost", "Off" ]
      default: "Other"
```

Here the control section contains `from` and `to` arrays. These form a one-to-one mapping to replace the received string.
The new string from the `to` array is then placed in the JSON under the new variable `nutcase.ups.status`. The original variable `ups.status` remains unchanged.

The string given in the `default` section is used for the output variable if the value of `ups.status` does not match any entry in the `from` list.

> [!WARNING]
> Please note that some UPS vendors use this field as a composite value while others send only a single string. For example, when a device is recharging following an outage some devices will send `ups.status` as `OL CHRG` while others may send `CHRG`, implying that if the device is charging then the line power must be present. You can use the composite enumeration, below, to reduce this issue.

### Composite Enumeration
**Usage:** `style: comp-enum`

This takes a variable string value and matches it from a list. Unlike the simple enumeration it splits the incoming variable string if there are multiple sub-strings and for each match in the `from` array it adds matched value in the `to` array in to a new variable. 

This provides a simple way to take things like status codes such as `OL` `OB` & `LB` and change them in to a human readable format.

An example of this rework is:

```yaml
  - from: ups.status
    to: nutcase.ups.status.composite
    style: comp-enum
    control: 
      from: [ "OL", "OB", "LB", "CHRG", "RB", "FSD", "BYPASS", "SD", "CP", "BOOST", "OFF" ]
      to: [ "On-Line", "On-Bat", "Low-Bat", "Charging", "Replace-Bat", "Force-Shutdown", "Bypass", "Shutdown", "On-Line", "Boost", "Off" ]
      default: "Other"
      join: "-"
```
The string given in the `default` section is used for the output variable if the value of `ups.status` does not match any entry in the `from` list.

The `join` keyword is optional and provides a way to specify what character is used between concatenated strings. If not given then the default is a single space character. This example uses a dash and so would result in an output such as `On-Line-Charging`

> [!TIP]
> If your UPS sends several codes in the status string then be careful to tailor the length of the substituted strings. If you intend to display the output string on something like HomePage then a long string may look untidy on your page.

### Ratio
**Usage:** `style: ratio`

This rework takes two variable values, a nominal value which would represent the normal maximum of a value and a percentage, such as the percent current load, and produces an integer product of the two. In the example below, if the `ups.realpower.nominal` is 500 and the `ups.load` is 20 (representing the output current being 20% of the device capacity) then the new variable created `nutcase.ups.load.watts` would be 100. This represents 20% of the nominal capacity, or 100W.

```yaml
  - from: ups.load
    to: nutcase.ups.load.watts
    style: ratio
    control: ups.realpower.nominal
```

### Client Count
**Usage:** `style: cl-count`

Returns a string into the variable named in the `to` field with information on the number of client computers which the serve reports as being slaved to it. `control` should be an array with the following 4 elements:

* The first element is an integer representing the **expected** number of clients. 
* The second element is a string which will be used if fewer clients than the number given above are reported
* The third element is a string which will be used if the correct number of clients are reported
* The fourth array element is a string which will be used if more clients than the number given above are reported

For each of the three strings a substitution point can be made. The substitution tags can be either:
* {c} - replaced by the number of clients reported by the server
* {d} - replaced by an unsigned number which is the difference between the expected number of clients and the reported number.

> [!TIP]
> The `from` field must list the **name of the UPS device**. You can find this by opening the JSON in a web browser if you don't know what it should be.

```yaml
  - from: ups
    to: nutcase.ups.client-count
    style: cl-count
    control: [ "4", 'Missing {d} of {c}', 'Clients OK ({c})', '{d} Extra']
```

In the example above, 
* if the number of clients that the server reports is 4 then the variable `nutcase.ups.client-count` will contain:
   * 'Clients OK (4)'
* if the number of clients that the server reports is 3 then the variable `nutcase.ups.client-count` will contain:
   * 'Missing 1 of 4'
* if the number of clients that the server reports is 5 then the variable `nutcase.ups.client-count` will contain:
   * '1 Extra'

### Client Check
**Usage:** `style: cl-check`

The array `control` should contain a list of IP addresses for the expected clients. The variable in the `to` field will contain a string as follows:

If all the IP addresses are found then the output will be: "All present"
If any one of the IP addresses are not found then the output will be: "Missing 1 (10.0.10.20)"
(Where the IP address of the missing client is listed in brackets)
If more than one client is missing then the string will report the number of missing clients and the _first_ IP address of a missing client from the `control` list.

> [!TIP]
> The `from` field must list the **name of the UPS device**. You can find this by opening the JSON in a web browser if you don't know what it should be.

```yaml
  - from: ups
    to: nutcase.ups.client-check
    style: cl-check
    control: [ '10.0.10.10', '10.0.10.178', '10.0.10.11', '10.0.10.9', '10.0.10.183', '127.0.0.1' ]
```
