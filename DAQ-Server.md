The purpose of the DAQ server is to allow controlling the Red Pitaya from a client computer. It is similar to the `scpi server` but its functionality is tailored for a specific application. If your needs are a little different, it should be straight forward to adapt the server code.

## Application

The application that the daq_server has been developed uses `D=1-4` Red Pitayas and and sends on each board a four tone sine wave. Each Red Vitaya has a main frequency while the multi-tone sending is used for decoupling electrical networks in a control loop

Once the server is started it is possible to modify the amplitude/phase of the send signal continuously...

# Starting the server



The daq_server can be started by hand using the commands

```
export LD_LIBRARY_PATH=/root/RedPitayaDAQServer/build/lib
/root/RedPitayaDAQServer/build/server/daq_server
```

# Setting up the server as a systemd service

The daq_server can also be started as a systems service

```
systemctl start daq_server
```

To enable it at startup type

```
systemctl enable daq_server
```
The output of the server is written to `/var/log/daq_server.log`