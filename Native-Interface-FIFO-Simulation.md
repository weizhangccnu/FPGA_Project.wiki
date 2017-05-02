# **Native Interface FIFO Simulation**
* Note that Vivado IDE version is 16.2 and Vivado IDE is run under Linux operation system (Centos 7.1).
## Customize FIFO IP Core
1. Double click "IP Catalog" button on Vivado IDE and search FIFO, then double click "FIFO Generator" button.Figure 1 shows the FIFO Generator (13.1) GUI.
![FIFO_Generator](https://github.com/weizhangccnu/FPGA_Project/blob/master/Image/FIFO_Generator.png)
**_Figure 1_** FIFO Generator
2. Configuration FIFO:
  * **Basic:** Interface Type:Native; FIFO implementation:independent clocks block RAM.
  * **Native Ports:** Read Mode: standard FIFO; Data Port Parameters: write width = 16, write depth = 512, read width = 8, Read depth = 1024;
  * **Status Flags:** Optional Flags: almost full flag and almost empty flag; Handshaking options: Do not set;  
  * **Data Counts:** Data Count Options: write Data Count width = 9 bits; Read Data Count width = 10;
3. The FIFO IP core summary is shown in Figure 2 after customizing.
![FIFO Summary](https://github.com/weizhangccnu/FPGA_Project/blob/master/Image/FIFO_Summary.png)
_**Figure 2**_ FIFO Summary
## Instantiation FIFO IP core on top module
1. In the Behavioral Simulatoin meun click IP source button then click fifo_generator_0.veo file, copy the contents to the top module .v file.
```VHDL
fifo_generator_0 your_instance_name (
  .rst(rst),                      // input wire rst
  .wr_clk(wr_clk),                // input wire wr_clk
  .rd_clk(rd_clk),                // input wire rd_clk
  .din(din),                      // input wire [15 : 0] din
  .wr_en(wr_en),                  // input wire wr_en
  .rd_en(rd_en),                  // input wire rd_en
  .dout(dout),                    // output wire [7 : 0] dout
  .full(full),                    // output wire full
  .almost_full(almost_full),      // output wire almost_full
  .empty(empty),                  // output wire empty
  .almost_empty(almost_empty),    // output wire almost_empty
  .rd_data_count(rd_data_count),  // output wire [9 : 0] rd_data_count
  .wr_data_count(wr_data_count)   // output wire [8 : 0] wr_data_count
);
```
2. Top module firmware link:[Top module firmware](https://github.com/weizhangccnu/FPGA_Project/blob/master/Native_Interface_FIFO/Native_Interface_FIFO.srcs/sources_1/new/Native_Interface_FIFO.v)

## Testbench script
1. Testbench script link:[Testbench script](https://github.com/weizhangccnu/FPGA_Project/blob/master/Native_Interface_FIFO/Native_Interface_FIFO.srcs/sim_1/new/Native_Interface_FIFO_Simulation.v)
2. Simulation results is shown in Figure 3.
![Simulation result](https://github.com/weizhangccnu/FPGA_Project/blob/master/Image/Simulation_results.png)
_**Figure 3**_ Simulation results
## What is the difference between standard read mode and First Word Fall Through read mode
1. For a standard FIFO read operation, after read enable is asserted and if the FIFO is not empty, the next data stored in the FIFO is driven on the output bus (dout) and the valid flag (VALID) is asserted.
2. The first-word fall-through (FWFT) feature provides the ability to look-ahead to the next word available from the FIFO without issuing a read operation.
## Summary
  - The first-word fall-through read mode is faster one clock period than standard read mode on the data out bus (dout).
  - Figure 1: A Boy.
![A Boy](http://image.so.com/v?ie=utf-8&src=hao_360so&q=QQ&correct=QQ&fromurl=http%3A%2F%2Fwww.touxiang.cn%2Ffeizhuliu%2Fjingtai%2F3503.html&gsrc=3#ie=utf-8&src=hao_360so&q=QQ&correct=QQ&fromurl=http%3A%2F%2Fwww.touxiang.cn%2Ffeizhuliu%2Fjingtai%2F3503.html&gsrc=3&lightboxindex=5&id=9d6d124bdb4ba9e79f00c4e5b850cf7b&multiple=0&itemindex=0&dataindex=6)