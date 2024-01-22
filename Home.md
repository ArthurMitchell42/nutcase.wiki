# NUTCase Wiki
## A **Network UPS Tools (NUT)** and **APC daemon** exporter to pass data to Prometheus and any JSON compatible applications

Welcome to the nutcase wiki!

### Key features
* A graphic interface showing key data over time with diagnostic information. <a href="https://github.com/ArthurMitchell42/nutcase/discussions/19"><img src="https://img.shields.io/badge/New_in_V0.3.0_Beta_1-8A2BE2"></a>
* Supports pulling data from NUT and APC servers and formatting the UPS status for the [Prometheus](https://prometheus.io/) logging system
* Supports formatting the UPS status as JSON for use with the beautiful [HomePage](https://gethomepage.dev/) app.
* The JSON output can be used with [Uptime Kuma](https://github.com/louislam/uptime-kuma) and other reporting, alarming and monitoring apps.
* Provides diagnostic information and usage information.
* Supports APC apcupsd servers for graphic display **and** metric scraping - **Use one Prometheus and Grafana dashboard for all servers.**
* Supports filtering of JSON elements to support simple monitoring apps. See [Filtering the JSON](https://github.com/ArthurMitchell42/nutcase/wiki/Using-the-JSON-returned-by-NUTCase#filtering-the-json-) <a href="https://github.com/ArthurMitchell42/nutcase/discussions/19"><img src="https://img.shields.io/badge/New_in_V0.3.0_Beta_4-8A2BE2"></a>

### How it work
NUTCase forms a bridge between any number of UPS server daemons and text/JSON consumers.

![What it does](https://github.com/ArthurMitchell42/nutcase/blob/6e7b52aa5cd89663476fa5558ab05a15233967aa/resources/structure_v2.png)

### Issues using NUTCase
Networking containers and servers can throw up issues which can usually be resolved with a few simple steps.
[**Please follow these steps before raising issues**](https://github.com/ArthurMitchell42/nutcase/wiki/Diagnosing-Connection-Issues)

### Using NUTCase

Please see [Running the NUTCase container](https://github.com/ArthurMitchell42/nutcase/wiki/Running-the-NUTCase-container) to get started

To access NUTCase see [Accessing and Using NUTCase](https://github.com/ArthurMitchell42/nutcase/wiki/Accessing-and-Using-NUTCase)

How to [use the JSON returned by NUTCase](https://github.com/ArthurMitchell42/nutcase/wiki/Using-the-JSON-returned-by-NUTCase)

Customising the data displayed on the [HomePage](https://github.com/ArthurMitchell42/nutcase/wiki/Customising-the-data-displayed-on-the-HomePage-app) app.

Using NUTCase with [Prometheus and Grafana](https://github.com/ArthurMitchell42/nutcase/wiki/Using-with-Prometheus-and-Grafana)

Setting up the [configuration file](https://github.com/ArthurMitchell42/nutcase/wiki/The-Configuration-File)

Using NUTCase with [APC devices](https://github.com/ArthurMitchell42/nutcase/wiki/NUTCase-and-APC's-apcupsd)
