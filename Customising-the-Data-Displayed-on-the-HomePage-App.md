To display the UPS data on a [HomePage](https://gethomepage.dev) page you use a [customapi widget](https://gethomepage.dev/v0.7.3/widgets/services/customapi).

![HomePage example](https://github.com/ArthurMitchell42/nutcase/blob/15578155abbdeea9f67940851eb1b176f525f863/resources/homepage-image.jpg)

A basic example of this is:

> [!WARNING]
> This example will need to be **customised for your UPS device name** unless you are using a Synology NAS as the server.

```yaml
- UPS-Other:
    - DS9 UPS:
        href: http://10.0.10.9:9995/log?lines=40
        description: DS9 UPS
        icon: http://10.0.10.9:9995/static/favicon.ico
        widget:
            type: customapi
            url: http://10.0.10.9:9995/json?target=10.0.10.9:3493
            refreshInterval: 60000 # In milliseconds, set to ~60s
            method: GET
            mappings:
                - field:
                    ups:
                      input.voltage
                  label: Input
                  format: text
                  suffix: V
                - field:
                    ups: battery.runtime
                  label: Runtime
                  format: float
                  scale: 1/60
                  suffix: Min
                - field:
                    ups:
                      ups.load
                  label: Power
                  format: text
                  suffix: "%"
                - field:
                    ups:
                      ups.status
                  label: Status
                  format: text
                  remap:
                    - value: "OL"
                      to: On-Line
                    - value: "OB"
                      to: Discharge
```

> [!TIP]
> To use NUTCase to make more substantial changes to variables that are more human friendly see [Reworking Variables](https://github.com/ArthurMitchell42/nutcase/wiki/Reworking-variables-using-the-configuration-file)

Where the url entry points to the NUTCase app and the target parameter points to the NUT server. See the [Accessing and using NUTCase](https://github.com/ArthurMitchell42/nutcase/wiki/Accessing-and-Using-NUTCase) for details of how to specify targets (servers).

If you want to see what UPS variables are available from your UPS then you can call the endpoint in a browser to get a list of entries.
Enter the following in your browser, changing the address, port and target parameter to match your set up.

`http://10.0.10.9:9995/json?target=10.0.10.9:3493`

You should then see a screen like this, listing the JSON data that was provided by the server

![Firefox JSON dump](https://github.com/ArthurMitchell42/nutcase/blob/15578155abbdeea9f67940851eb1b176f525f863/resources/json-firefox.jpg)

From this you can, for example, access the UPS load data as a field in HomePage by putting field, followed by an indented line with the UPS name (ups in this example from a Synology NAS is their default). The name could easily be different however such as _aps-ups_ or _my-ups_ etc.
You can then add the variable name such as _ups.load_ or _ups.model_ for example.

The HomePage API page gives simple examples of manipulating JSON data to scale a numeric for example or to map the basic status messages such as OL, OB, LB etc. to more human readable strings.
