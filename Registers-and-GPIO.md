# Registers

The communication between the FPGA and the processor is performed by using special RAM adresses. The `rp-daq-lib` provides an abstract access to those RAM blocks. In order to give a deeper understanding of the underlying logic, the different modes and settings are described in the following. The registers can be read and set via the `monitor` tool. Just use `monitor <address>` for reading and `monitor <address> <value>` for writing.

## DAC configuration

The memory address `0x40000000` is used to set frequency, amplitude and phase of the four tone sine generators available on each of the two fast DACs. The rightmost bits are used for the 13 bit unsigned amplitude values which are arranged in 16 bit blocks with the three leading bits set to zero. The 256 bits in the middle are used for the frequency. Each frequency occupies 32 bit. The leftmost 256 bits are used for the phase information. Frequency and phase can be calculated by using the formulas in the [DDS Compiler documentation](https://www.xilinx.com/support/documentation/ip_documentation/dds_compiler/v6_0/pg141-dds-compiler.pdf). The organization is in all cases from left to right DAC channel 2 tone 4 to tone 1 and then channel 1 tone 4 to 1 (channel 1 tone 1 has the LSB). See the section for the configuration register on how to change the mode between standard and rasterized.

## ADC status

The memory address `0x40001000` contains the write pointer of the ADC. The data from the ADCs is 16 bit wide and is interleaved as `[channel 2|channel 1]` resulting in 32 bit at 125MHz divided by the decimation factor. Since the bus used for the communication with the RAM is 64 bits wide, two 32bit blocks are sent together. Therefore, the pointer increases every two samples.

## PDM configuration

The memory address `0x40002000` is used to set the 11 bit slow DAC values arranged in 16 bit blocks. They are sorted as `[channel 4|channel 3|channel 2|channel 1]`.

## PDM status

Since the processor needs some feedback whether the values given in the configuration have been used yet, the status register at memory address `0x40003000` contains the currently written DAC data. If the contents of `0x40002000` equal the contents of `0x40003000`, a new value can be written.

## Reset status

The memory address `0x40005000` contains the status of various resets. Please refer to the [reset manager module](https://github.com/tknopp/RedPitayaDAQServer/blob/master/src/fpga/hdl/reset_manager.v) for further information, since this is mainly FPGA internals.

## Configuration

The configuration is at address `0x40004000` and has 64 bits in total. 
Higher 32 bits: The lowest two bits are used for the sign of the DC signal.
Lower 32 bits: The 16 highest bits are used for the decimation factor (8-8192). Within the next eight bits, the higher ones are used for setting DIO7_P, DIO7_N, DIO6_P and DIO6_N while the lower ones are used for setting the different modes. The rightmost bit is used to switch between continuous (low; default) and triggered mode (high). The next bit enables a watchdog mode. If the watchdog is active, it waits for a flank on a dedicated pin within 100ms. If no flank is detected, all DACs are disabled. In triggered mode, a pin is used to distribute a mutual start signal for both the fast ADCs and the DACs. The third bit activates the pin for the master trigger. The fourth one can be used to enable or disable the instant reset pin (default is 'disabled'). The rightmost eight bits are used from left to right for changing the DAC mode from standard (low) to rasterized (high) and setting the signal type for both channel B and A. The available types are sine (0), DC (1), square wave (2), triangle (3) and sawtooth (4). The amplitude, phase and frequency of the signals are set in the same registers as the sine.

`|unused (30 bit)|DC sign B|DC sign A|decimation (16 bit)|DIO (4 bit)|instant reset (1 bit)|master trigger(1 bit)|watchdog (1 bit)|ADC mode (1 bit)|DAC mode channel B (1 bit)|DAC mode channel A (1 bit)|signal type channel B (3 bit)|signal type channel A (3 bit)|`

# GPIO

Please refer to the [documentation](http://redpitaya.readthedocs.io/en/latest/developerGuide/125-14/extent.html) for the location of the pins. The following pins are used:

* DIO0_P for the ADC and DAC trigger. Connect it with the master's DIO5_P to distribute the trigger signal to all RPs including the master. As long as the input is high, the DACs and ADCs are running.
* DIO1_P is the input for the watchdog (see configuration register section for further details)
* DIO2_P is used to acknowledge a received watchdog signal.
* DIO3_P can be set to high, to stop all DACs instantly.
* DIO4_P outputs a high for 10 ms after a 100ms pause on low to provide an alive signal.
* DIO5_P can be set to high via the configuraton register to provide the mutual trigger signal. 
* DIO7_P, DIO7_N, DIO6_P, DIO6_N can be used as arbitrary outputs set via the server.