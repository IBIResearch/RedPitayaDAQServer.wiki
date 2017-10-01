# Introduction

This project provides a basis for using the Red Pitaya (or now STEMlab 125-14) for data acquisition. This alone is nothing that can't be achieved with the standard libraries and images. But sometimes, having only two fast ADCs and two fast DACs is not enough. With the FPGA image and the server provided in this project, you can daisy chain multiple units and synchronize them to use the same clock. This allows for using all DACs and ADCs together without having to worry about phase shifts due to small clock speed differences. Depending on your networking hardware you can continuously acquire the signals of the fast ADCs at a decimation of up to 8.

For building your own version you need

* the amount of Red Pitayas you need for your project
* SATA cables for the daisy chaining
* some cables for connecting the extension connector ports used for the synchronization signal
* soldering skills for changing the clock source of the ADCs
* a gigabit (or more) switch for connecting all the RPs to the network

# Features

The project does not only provide means for synchronization but also

* the ability to generate four tone sine signals on the fast DACs
* upload of LUTs for the slow DACs
* access to the slow ADCs
* a watchdog mode for using e.g. an Arduino or Raspberry Pi as a security device for your whole setup
* an instant stop pin for stopping all DACs in case of a system failure

# Getting started





Copy new bitfile to Red Pitaya: scp ./system_wrapper.bin root@<IP>:/root/RedPitayaDAQServer/bitfiles/<master,slave>.bin