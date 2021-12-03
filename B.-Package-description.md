## 1. Processor

The whole library builds upon the concept of processor. A processor can seamlessly handle an instance of a driver or an instance of a surrogate model, making it behave in the exact same way, from an external point of view. This enables to create complicated experiments for custom circuit designs of DNPUs using simulations, and easily validate that the solutions obtained from simulations correspond to those of real hardware DNPU devices.

There are four different types of processors, represented with the string flag 'processor_type' on the configurations of a processor:

- cdaq_to_cdaq: It supports hardware setups using cDAQ to cDAQ modules in a rack.
  
- cdaq_to_nidaq: It supports hardware setups using cDAQ to cDAQ modules in a rack.
  
- simulation: The processor will use a neural network that has been previously trained on the input-output data relationship of a dnpu. It can also enable the simulation of noise, and the application of the amplification correction.
  
- simulation_debug: It supports the simulation of a HardwareProcessor class using a surrogate model. This type is for enabling debugging of the HardwareProcessor class without needing a hardware setup.
  

More information about the hardware setups can be found in Section 5 of the introduction of the official wiki: [A. Introduction · BraiNEdarwin/brains-py Wiki · GitHub](https://github.com/BraiNEdarwin/brains-py/wiki/A.-Introduction)