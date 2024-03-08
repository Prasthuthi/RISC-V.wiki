### DATAPATH AND CONTROLLER:

Processors consist of two main components: 

A datapath and a controller. 
* The datapath is the hardware that performs all the required operations.
   > For example: ALU, registers, and internal buses.
* The controller is responsible for telling the datapath what to do according to the instructions in the executing program.
   > For example: switching, operation selection, data movement between ALU components, etc.

![datapath drawio (1)](https://github.com/Prasthuthi/RISC-V/assets/126679863/e7ead5a0-65b2-4a44-96e3-19be3be56873)

Two kinds of signals which flows from controller to data path and data path to controller.
* There are control signals which go from the controller to data path
* The status signal which comes from the data path to controller which help the controller in deciding the action.



