# Registers

The communication between the FPGA and the processor is performed by using special RAM adresses. The `rp-daq-lib` provides an abstract access to those RAM blocks. In order to give a deeper understanding of the underlying logic, the different modes and settings are described in the following.

## DAC configuration

The memory address `0x40000000` is used to set frequency, amplitude and phase of the four tone sine generators available on each of the two fast DACs. The rightmost bits are used for the 13 bit unsigned amplitude values which are arranged in 16 bit blocks with the three leading bits set to zero. The 256 bits in the middle are used for the frequency. Each frequency occupies 32 bit. The leftmost 256 bits are used for the phase information. Frequency and phase can be calculated by using the formulas in the [DDS Compiler documentation](https://www.xilinx.com/support/documentation/ip_documentation/dds_compiler/v6_0/pg141-dds-compiler.pdf). See the section for the configuration register on how to change the mode between standard and rasterized.