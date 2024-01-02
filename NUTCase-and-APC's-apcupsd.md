## APC Support
Support for APC is at an early stage and reworking variables is not yet supported. I plan to add this as soon as I can gather enough JSON captures to make a working test bench.

I don't currently have access to a live APC device and so I would be very grateful for any JSON captures from any APC devices with the model name. If you can help, please attach the JSON files to an issue and I will check and update support for APC when possible.

## Example configurations
Thanks to [Duridblack](https://github.com/Druidblack) for this advice.

The data supplied by the APC apcupsd is quite different to that which is supplied by a NUT server, therefore the contents of the JSON will differ.

An example configuration for your homepage `services.yaml` which returns useful data is:

```
   - APC Back-UPS ES 700G:
        href: http://X.X.X.X:9995/log?lines=40
        description: APC Back-UPS ES 700G
        icon: ups.png
        widget:
            type: customapi
            url: http://X.X.X.X:9995/json?mode=apc&target=Y.Y.Y.Y:3551
            refreshInterval: 60000 # In milliseconds, set to ~60s
            method: GET
            mappings:
                - field: 
                    APC Back-UPS ES 700:
                      LINEV
                  label: Input
                  format: text
                - field: 
                    APC Back-UPS ES 700: BCHARGE
                  label: Battery charge
                  format: text
                - field: 
                    APC Back-UPS ES 700:
                      LOADPCT
                  label: Power
                  format: text
                - field: 
                    APC Back-UPS ES 700:
                      UPSMODE
                  label: Status
                  format: text
                  remap:
                    - value: "OL"
                      to: On-Line
                    - value: "OB"
                      to: Discharge
```

