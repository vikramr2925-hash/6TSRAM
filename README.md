# 6TSRAM
Excited to share my mini project on 6T SRAM Design and Analysis

Through this project, I explored how a 6T SRAM cell stores data using cross-coupled inverters and how it operates in different modes like hold, read, and write.

One of the key learnings for me was understanding stability of SRAM:
* In hold mode, the cell remains stable with maximum SNM since there is no external disturbance
* During read/write operations, access transistors introduce disturbances, affecting stability

I also analyzed:
* Voltage Transfer Characteristics (VTC) – steeper curves indicate better gain and noise immunity
* Butterfly Curve – used to determine Static Noise Margin (SNM), which defines how much noise the cell can tolerate
* Corner Analysis – helped me understand how SRAM behaves under real-world variations (process, voltage, temperature)

This project gave me a clear understanding of how memory stability and reliability are maintained in practical VLSI design.

