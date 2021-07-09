## 3. User instructions ##



 *   [![Tools](https://img.shields.io/badge/brainspy-smg-darkblue.svg)](https://github.com/BraiNEdarwin/brainspy-smg): Library for creating surrogate models of devices.
 *   [![Theory](https://img.shields.io/badge/brainspy-tasks-lightblue.svg)](https://github.com/BraiNEdarwin/brainspy-tasks) An example library on the usage of brains-py for simple tasks such as VC-Dimension or the Ring classifier.

![Insert image](https://raw.githubusercontent.com/BraiNEdarwin/brains-py/master/doc/figures/packages.png)



### 1.3 Processors ###

The processor is the key unit for this package. It enables to seamlessly use Hardware or Software (Simulation) based  DNPUs. The structure of the processors is as follows:

* **DNPU**: is the main processing unit, which contains several control voltages declared as learnable parameters.
* **Processor**: Each DNPU contains a processor. This class enables to seamlessly handle changes of processor form Hardware to Software or vice versa. To change the processor of a DNPU simply call the hw_eval function with a new processor instance or configurations dictionary.
  * **Software processor** (SurrogateModel): It is a deep neural network with information about the  control voltage ranges, the amplification of the device and relevant noise simulations that it may have.
  * **Hardware processor**: It establishes a connection (for a single, or multiple hardware DNPUs) with one of the following National Instruments measurement devices:
    * CDAQ-to-NiDAQ
    * CDAQ-to-CDAQ
      * With a regular rack
      * With a real time rack

You can also find additional information here:

* [Configuration files](https://github.com/BraiNEdarwin/brains-py/blob/master/doc/CONFIGURATION_FILES.md)

  