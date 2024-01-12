## Basic Structure

The contents of the JSON response contains some basic information about the server such as IP data and software version. Also at the top level there will be one entry per UPS device serviced by this server. The entry key is the device name set in the NUT or APC server configuration. 

```json
{
   "server_version": "---------", 
   "server_address": "10.X.X.X", 
   "server_port": 3493, 
   "ups1-name": {UPS Information}
   "ups2-name": {UPS Information}
}
```

> [!NOTE]
> If you have a commercial NAS device you may not have control over the name or description. For example a Synology NAS will always name the device `ups` and the  description will be `Description unavailable`

## The UPS Device Data

Below each UPS device name there are two constant keys, `description` and `clients` along with a list of key-value pairs of the UPS information which the server returns.

```json
{
   "server_version": "---------", 
   "server_address": "10.X.X.X", 
   "server_port": 3493, 
   "ups-name": 
   {
      "description": "------------", 
      "battery.charge": "100", 
        ---- Other variables ---- 
      "clients": {UPS Information}
   }
}
```

## Client Devices

Below `clients` there are two keys, `list` and `count`. The list is only supported by NUT servers, not APC daemons and may or may not be provided by the server depending on the implementation. If the clients are not provided by the server than the key and list will be present but empty.

> [!TIP]
> A _'client'_ in this context is a computer with the NUT-Tools installed in _'slave'_ mode so that when the _'master'_ server sends out alerts or a shutdown command the _'client'_ will shut down.

The `count` value gives the number of entries in the `list` and is provided to make it easy to display the number of dependant machines on a dash board such as HomePage.

```json
{
   "server_version": "---------", 
   "server_address": "10.X.X.X", 
   "server_port": 3493, 
   "ups-name": 
   {
      "description": "------------", 
      "battery.charge": "100", 
        ---- Other variables ---- 
      "clients": 
      {
         "count": 4, 
         "list": ["10.A.A.A", "10.B.B.B", "10.C.C.C", "127.0.0.1"]
      }
   }
}
```

You may see the local loop back IP address (`127.0.0.1`) listed as a client. This indicates that the device acting as the server is also monitoring the UPS state in order to shut itself down.
