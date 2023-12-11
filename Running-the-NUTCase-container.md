## Parameters

The most basic requirements to run NUTCase are:
* A volume mapping to the location you place the configuration file and to which the log is written
* A port mapping to expose the container end-point

## Docker CLI

```shell
docker run -d \
        --name NUTCase \
        -v /path/to/config:/config \
        -e TZ=Europe/London  \
        -p 9995:9995 \
        --restart always \
        kronos443/nutcase:latest
```

## Docker Compose

The minimal configuration:<br>

> [!TIP]
> This assumes you have set the appropriate variables for docker compose

```yaml
---
version: '3.9'
services:
  nutcase:
    image: kronos443/nutcase:latest
    container_name: NUTCase
    restart: always
    user: "$PUID:$PGID"
    ports:
      - "$NUTEXPORT_PORT:9995"
    volumes:
      - '$DOCKER_DIR/nutcase:/config'
    environment:
      TZ: $TZ
```

## Advanced Usage

| Parameter | Function | Notes |
| --------- | -------- | -----:|
| <b>Volume mappings</b> |  |  |
| /path/to/config:/config | The directory on your host that is shared with the container. The log file will be generated here. | <b>Required</b> |
| <b>Environment variables</b> |  |  |
| LOG_FILE | Changes the name of the logfile. | <b>Optional</b><br>Default: nutcase.log |
| LOG_REQUESTS | Controls whether each HTTP request to NUTCase is recorded in the logfile. | <b>Optional</b><br><i>Options: true false</i><br>Default: true |
| LOG_REQUESTS_DEBUG | Controls whether details of each HTTP request to NUTCase is recorded in the logfile. This can be verbose and is intended for detailed investigations only. | <b>Optional</b><br><i>Options: true false</i><br>Default: false |
| ORDER_METRICS | Controls whether the metrics are reported in the same order as the HON95 container send them to Prometheus. Otherwise the variables are reported in the order the server sends them. | <b>Optional</b><br><i>Options: true false</i><br>Default: true |
| PORT |Sets the port that NUTCase binds to. This is generally only required if you set the container network mode to ***host*** since in bridge mode the port mapping controls which port is mapped. | <b>Optional</b><br>Default: 9995 |
| TZ | Time zone, e.g. Europe/London. | <b>Optional</b> but specifying this means the log times will be in the local time zone rather than UT |

> [!TIP]
> To help diagnostics and see what information the server is returning about the UPS you can use optional variables such as LOG_LEVEL.

```yaml
---
version: '3.9'
services:
  nutcase:
    image: kronos443/nutcase:latest
    container_name: NUTCase
    restart: always
    ports:
      - "$NUTEXPORT_PORT:9995"
    volumes:
      - '$DOCKER_DIR/nutcase:/config'
    environment:
      TZ: $TZ
      # LOG_LEVEL - DEBUG INFO WARNING ERROR CRITICAL & FATAL are the options
      LOG_LEVEL: INFO  
      LOG_FILE=your-file-name.log
      LOG_REQUESTS: True
      LOG_REQUESTS_DEBUG: False
      ORDER_METRICS: True
    healthcheck:
      test: wget --spider -q  http://localhost:$NUTEXPORT_PORT/help
      interval: 3m30s
      timeout: 10s
      retries: 2
      start_period: 30s
```

> [!NOTE]
> The log files will rotate when the reach **250KB** and up to 5 versions will be kept with the extensions <i>.log.1, .log.2, .log.3, .log.4, .log.5</i>
