# # Mixed Signal Circuit Design and Simulation Marathon
# 3-bit CMOS based TIQ comparator Flash ADC
* Abstract
* Reference Circuit Diagram
* Reference Waveform
* Circuit Details
* Circuit Diagram of TIQ Comparator
* Truth Table
* Software Used
* * eSim
* * NgSpice
* * Makerchip
* * Verilator
* Circuit Diagram in eSim
* Verilog Code
* Makerchip
* Makerchip Plots
* Netlists
* NgSpice Plots
* Steps to run and generate NgVeri Model
* Steps to run this project
* Acknowledgements
* References
# Abstract
This design describes a 3-bit high-speed and low-power Flash Analog to Digital Converter. The conventional Flash ADC contains the resistor ladder network, comparator, and encoder. Power consumption is higher in typical Flash ADCs since resistor ladder networks are used. The Threshold Inverter Quantization (TIQ) comparator and mux-based encoding technique has been employed in 3-bit Flash ADC to get over this problem and speed up the conversion rate. These designs increase speed and reduce power consumption by employing simply a series of inverters and multiplexers.
# Reference Circuit Diagram
Given attached is the block diagram for TIQ comparator based 3-bit Flash type ADC.

![diagram](https://user-images.githubusercontent.com/114692581/194697017-283623c1-a901-4f7f-9798-6264ac4d1deb.png)

