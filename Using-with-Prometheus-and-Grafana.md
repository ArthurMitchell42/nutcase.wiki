## The Chain of Connection

Grafana is an excellent tool for pulling together large amounts of data into a visual representation.

In order to use it with you UPS you need to connect four items together.
* Your UPS NUT server must be set up to provide status information
* NUTCase should be able to access the NUT server data socket
* Prometheus should be configured with a _job_ to scrape NUTCase and record the data
* Grafana should be configured to use Prometheus as one of it's data sources

Configuring Prometheus and Grafana is quite involved but there are many tutorials out there to help.

Once NUTCase is running in your system Prometheus and other data capture systems can use it to _scrape_ data from any number of NUT servers by setting the `target` address on requests.

## Visualising the captured data with Grafana

[A suitable Grafana dashboard](https://grafana.com/grafana/dashboards/14371-nut/)

![Grafana](https://github.com/ArthurMitchell42/nutcase/blob/1c986d409903a0b9f0822c4959ef747dae8814d2/resources/grafana.jpg)