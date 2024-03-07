Displaying information from a UPS involves a number of sub-systems and various networking issues. It’s not uncommon to have problems setting up such a system but by following these steps you should be able to diagnose and resolve problems.

> [!IMPORTANT]
> Your NUT server must be functioning before trying to run NUTCase or you will only recieve errors.

<h2><span style="color:red">Please work through these steps before raising issues</span></h2>

The system usually consists of 3 elements,
* A server that your UPS is plugged into Which runs the NUT-tools.
* A machine running docker with the NUTCase container running on it.
* HomePage running on a docker node.

These could all run on the same machine or each on a separate device. In either case the key to diagnosing issues is to check links between these sub-systems.

If you get a red box on the HomePage customapi widget reporting an error then follow these steps to isolate the issue:

1. **Check whether NUTCase running and is receiving data from the NUT server**
Open a web browser and enter the address of the NUTCase instance (n.n.n.n) with the configured port (default 9995), followed by the help path:

```http://n.n.n.n:9995/help```

If the page loads then NUTCase is running and configured.

On the web browser enter the address of the NUTCase instance (n.n.n.n) with the configured port (default 9995), followed by the target which is the address of the NUT server (s.s.s.s):

```http://n.n.n.n:9995/json?target=s.s.s.s:3493```

If this returns JSON data then the issue is with your HomePage configuration or container.
If this returns an unfound error then move to the next step.

2. Check if your NUT server is operating correctly

On a suitable machine run telnet and connect to the NUT server machine and port:

``telnet s.s.s.s 3493```

If the command connects to the server then type **in upper case** VER and press return. The server should print a string indicating the version of the NUT server software.

```shell
  VER
    DSM7-1-1-42930-workplus-version2-repack-42930-220712
  LIST UPS
    BEGIN LIST UPS
    UPS ups "Description unavailable"
    END LIST UPS
```

If the connection is refused or you get an error message starting with ERR … then go to the debugging the NUT server.

After this type LIST UPS **again in upper case**, and press return. You should see something like this:

```
BEGIN LIST
END LIST
```

You should see at least one UPS listed between the start and end lines. Make a not of this name, you will need it to use the JSON later on.

If all the steps in stage 2 perform as expected the run NUTCase with the LOG_LEVEL variable set to DEBUG and check the log output in the NUTCase.log file.

3. Debugging the NUT server

If the telnet connection is refused then follow the steps in (a)

If the connection succeed but the VAR and LIST commands give an error then follow steps in (b)

#### (a) Network connectivity issues can be complex, please follow these steps carefully in order.

Check if there are any firewall rules on any machine that are blocks communications.

Log into the machine that runs you NUT server and check the following:

Look at the **/etc/nut/upsd.conf**

It should have something like this in it.

```LISTEN 0.0.0.0 ```

There may be more than one address listed but to ensure that it can be reached by any machine the value should be 0.0.0.0. This will allow the NUT server to listen on all physical and virtual interfaces and should allow docker containers, even on the same machine to connect.

Once the file is edited, restart the server.

If telnet still does not connect log into the machine running the NUT server and check that the port, 3493 is open and being listened to with this:

```netstat -tulpn | grep 3493 ```

If your distribution does not use net stat then you may need to use ss instead. Check your distribution documentation on how to find open ports

If all is well you should see something like:

```tcp 0 0 0.0.0.0:3493 0.0.0.0:* LISTEN -  ```

This checks that the upsd daemon is correctly configured. If you still can’t access the NUT server through telnet then you have a networking issue beyond the scope of this document.

Another check you can make to see that you NUT server is correctly configured is to log in to the machine hosting the NUT server and type:

```upsc -l```

You should see Something similar to the following

```
Init SSL without certificate database
apcmain
```

This is a list of the UPS devices that are being handled by the NUT server. If it’s empty or returns an error then your UPS device is not being handled correctly, please consult the NUT tools documentation.

The name of the UPS device in this example is apcmain. This will vary depending on the make, model and configuration you set when setting up the NUT tools. Other names you may see here are ups, ups1, aPc, server ups etc. You will need to know this name to access the JSON returned by NUTCase.

#### (b) It is likely that your NUT server requires some type of authorisation. Check the settings file of the NUT server or if you are using a NAS, or other pre-configured system, consult the documentation on authorisation.

For example, the Synology DSM OS requires the IP address of every client to be added to the Control panel->Power->UPS tab and click the authorised addresses button. As NUTCase is a docker container you must add the IP address of the NUTCase container, which is not necessarily the address of the machine running docker. Check the docker documentation or the system you use to run containers to fine the IP address in use. Docker networking is beyond the scope of this document.

Other systems may have other authorisation methods, please check the documentation of your server.

Note that at the moment NUTCase does not support password authentication. Since most servers do not use method this is not thought to be a serious limitation however this may be added in future if the requirement arises.
