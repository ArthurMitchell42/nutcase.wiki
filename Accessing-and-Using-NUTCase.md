## Introduction

NUTCase is accessed through a single HTTP connection. The path (end-point) after the address and port along with the parameters on the URL determine what NUTCase returns as data.

## End-Points

Valid end points are:

| Path | Function | Notes |
| ---- | -------- | ----- |
| / | Displays the GUI with information from a selected device | **Only available from Beta versions of V0.3.0** |
| **/help** | Returns a page of usage information |  |
| **/log** |  View the the last default (20) number of lines from the log  |  Optionally takes lines as a parameter |
| **/health**   | Returns a JSON response **{ "OK": "true" }** | Use with monitoring applications such as Uptime Kuma etc. |
| **/metrics** | Returns the UPS information as text suitable for scraping by Prometheus | Cannot be used with **mode=apc** |
| **/json** | For JSON output compatible with HomePage and Webhooks. | Requires an address using **target** or **addr** see below |
| **/raw** | JSON containing all, unprocessed, data received from the server. | This is intended for diagnostics only. |
| **/apclog** | Displays the event data from an APC apcupsd server. | Must be used with **mode=apc** |

## Parameters

Valid URL parameters are:

| Path | Function | Notes |
| ---- | -------- | ----- |
| **lines** | Only valid when calling **/log** | http://(nutcase-ip):(nutcase-port)/log?lines=40 |
| **mode** | Only valid when calling **/json** or **/raw** | **Options:** nut apc<br>**Default** nut (no need to specify) |
| **target**  | Specifies the address and, optionally, port of the target server | Used **only** with these end points: **/json /metrics /raw /apclog** |
|   | **Format:** |  |
|   | http://(nutcase-ip):(nutcase-port)/json?target=10.20.30.40 | Sets the server address. <br>The default port is inferred by the mode (**apc** or **nut**) |
|   | http://(nutcase-ip):(nutcase-port)/json?target=10.20.30.40:4567 | Sets the server address and explicitly sets the port |
| **addr**  | Specifies the address of the target server | Sets the server address. <br>The default port is inferred by the mode (**apc** or **nut**) but can be set explicitly by adding a **port** parameter<br>Used with these end points: **`/` `/json` `/metrics` `/raw` `/apclog`** |
|   | **Format:** |  |
|   | http://(nutcase-ip):(nutcase-port)/json?addr=10.20.30.40 | Sets the server address. <br>The default port is inferred by the mode (**apc** or **nut**) |
|   | http://(nutcase-ip):(nutcase-port)/json?addr=10.20.30.40&port=4567 | Sets the server address and explicitly sets the port, if a non-statndard one is in use. |
| **port**  | Specifies the port of the target server | Explicitly defines the **port** when using **addr** |
