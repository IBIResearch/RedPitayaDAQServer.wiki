# DAQ Server

The purpose of the DAQ server is to allow controlling the Red Pitaya from a client computer. It is similar to the `scpi server` but its functionality is tailored for a specific application. If your needs are a little different, it should be straight forward to adapt the server code.

## Application

The application that the daq_server has been developed uses `D=1-4` Red Pitayas and and sends on each board a four tone sine wave. Each Red Vitaya has a main frequency while the multi-tone sending is used for decoupling electrical networks in a control loop

Once the server is started it is possible to modify the amplitude/phase of the send signal continuously...