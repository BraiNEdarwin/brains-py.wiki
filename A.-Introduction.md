## Dopant Network Processing Units (DNPUs) ##

A Dopant Network Processing Unit (DNPU) is a novel concept for an electronic material which can exhibit a highly tunable non-linear direct current. A DNPU can be fabricated using a semiconductor as host (*e.g.,* Silicon) which is lightly doped (positive or negative type) with a conductive material (*e.g.,* Boron). This combination of material can be fabricated in a nano-scale active region of contacted by several electrodes. When a voltage is applied to some of these electrodes, the dopants in the active region form an atomic-scale network through which the electrons can hop from one electrode to another, causing a non-linear current to flow in remaining electrodes. The relationship between the voltage(s) and current(s) is non-linearly dependent.

 Electrodes in a DNPU can be classified into the following groups:

 *   Activation electrodes: These electrodes receive input voltages (V) that will be used to obtain a non-linear output. The input range for these electrodes typically ranges from -1.2 to 0.7. Outside these outputs the resulting output signal can become noisy [[1]](https://doi.org/10.1038/s41565-020-00779-y). In the image below, activation electrodes range from e0 to e6. These electrodes can be of two types:
      *   Data input electrodes: The data from a particular task that wants to be resolved. For example, if the intention was to make the DNPU behave as an XOR boolean gate, two data input electrodes could be used for receiving the combination of all possible input signals (00, 01, 10, and 11) [[1]]((https://doi.org/10.1038/s41586-019-1901-0)).  In the image below, data input electrodes are e2 and e1.
      *   Control electrodes: The electrodes that will be used in order to control that the output signals behaves as desired when trying to resolve a particular task. For example, if the intention was to make the DNPU behave as an XOR boolean gate, these electrodes would control the output signal in such a way that it exhibits the outputs 0, 1, 1, 0, for each of the inputs 00, 01, 10, and 11 respectively. In the image below, control electrodes are e0, e3, e4, e5, and e6.
 *   Readout electrodes: The resulting current (in nA) is measured using these electrodes. In the image below, the readout electrode is e_out



![Insert Image](https://raw.githubusercontent.com/BraiNEdarwin/brains-py/master/doc/figures/dnpu.png)The principle of a DNPU can be exploited in different ways, as different materials can be used as dopant or host and the number of electrodes can vary. This package supports the exploration of functionality using DNPUs, regardless of their material, and/or number of electrodes. More information on the concept of DNPUs and some of its applications can be found in [[1]]((https://doi.org/10.1038/s41586-019-1901-0))[[2]](https://arxiv.org/abs/2007.12371). Below, an artistic representation of a DNPU with eight electrodes, fabricated with Silicon and Boron.

## Training process for a single DNPU

In order to tune the output current(s) for a particular purpose, the device can be trained. The training process consists on searching the optimal control voltages such that the DNPU exhibits the desired non-linearity for a particular task (*e.g.,* making the device behave as an XOR boolean gate). Once the optimal control voltage values are found, these can always be used to make a particular DNPU behave in a particular way. The DNPU is expected to maintain the same control voltages for a particular task over time. 

A single DNPU can be trained using the following algorithms:

- **Genetic Algorithm**: In computer science and operations research, a genetic algorithm (GA) is a meta-heuristic inspired by the process of natural selection that belongs to the larger class of evolutionary algorithms (EA). Genetic algorithms are commonly used to generate high-quality solutions to optimization and search problems by relying on bio-inspired operators such as mutation, crossover and selection. This algorithm is suitable for experiments with reservoir computing [[3]](https://books.google.nl/books?hl=en&lr=&id=0eznlz0TF-IC&oi=fnd&pg=PP9&ots=shoJ1029Jc&sig=wZ2khjtK5Gf468MmMZ-xOxepr1M&redir_esc=y#v=onepage&q&f=false).
- **Gradient Descent**: Gradient descent is a first-order iterative optimization algorithm for finding the minimum of a function. To find a local minimum of a function using gradient descent, one takes steps proportional to the negative of the gradient (or approximate gradient) of the function at the current point. If, instead, one takes steps proportional to the positive of the gradient, one approaches a local maximum of that function; the procedure is then known as gradient ascent [[4]](https://doi.org/10.1057/palgrave.jors.2600425).

For a single DNPU, both algorithms can be applied in the following flavours:

- **On-chip**: It enables to find adequate control voltages for a task measuring directly a hardware DNPU.

- **Off-chip**: More information about this technique can be found in [[1]](https://doi.org/10.1038/s41565-020-00779-y)[[2]](https://github.com/BraiNEdarwin/brainspy-smg). It consists of three main stages:

  1. Creating a surrogate model that simulates the input-to-output relationship of the electrodes of a given DNPU. The surrogate model can be created using the Surrogate Model Generator (SMG) repository [[2]](https://github.com/BraiNEdarwin/brainspy-smg). This is divided into two main stages:

     - The input-output data is gathered from the hardware DNPU by measuring it using one of our hardware setups.  
     - With the input-output data a deep neural network is trained using the Pytorch library.

  2. Finding adequate control voltages on simulation. The parameters of the deep neural network simulating the DNPU are frozen. The different control voltages applied to the control electrodes are declared as learnable parameters. The adequate control voltages are found using any of the gradient descent optimisation techniques offered by Pytorch. Save the pytorch model with the adequate control voltages. This training can happen on any computer, as long as it supports running the code of this repository. 

  3. Validate the results on the hardware DNPU. The saved model can be loaded on one of the setup computers. The configurations of the setup can be loaded into the new model. The model can be seamlessly run on the hardware, without having to program anything on top.

     

## Designing multi DNPU circuits  ##

The off-chip training flavour simulates the input-to-output relationship of the electrodes of a DNPU using a deep neural network. The input data is gathered from the hardware DNPU using one of our hardware setups. WThe neural network simulating the DNPU is trained using the Pytorch library on the Surrogate Model Generator (SMG) repository [[2]](https://github.com/BraiNEdarwin/brainspy-smg). Once the simulation model is produced, its parameters are frozen, and the control voltages applied to the model are declared as learnable parameters. Using different models of DNPUs, and taking advantage of the modules provided by Pytorch library, the code from this repository can be used to quickly simulate circuits consisting of one or more DNPUs. The circuits can be trained using any of the different gradient descent techniques provided by Pytorch. 

This framework enables to explore different mathematical operations, corresponding to circuit operations which can be applied to the outputs of DNPU models, helping to find different possible hardware designs for DNPU architectures.  Additionally, the framework helps to save models, and enables to seamlessly validate the results obtained on the different hardware setups by reproducing the information stored in these models.

## Hardware setups ##



## Bibliography ##

[1] HCR Euler, MN Boon, JT Wildeboer, B van de Ven, T Chen, H Broersma, PA Bobbert, WG van der Wiel (2020). A Deep-Learning Approach to Realising Functionality in Nanoelectronic Devices. [https://doi.org/10.1038/s41565-020-00779-y](https://doi.org/10.1038/s41565-020-00779-y)

[2] https://github.com/BraiNEdarwin/brainspy-smg

[3] Mitchell, Melanie (1996). An Introduction to Genetic Algorithms. Cambridge, MA: MIT Press. [ISBN 9780585030944](https://books.google.nl/books?hl=en&lr=&id=0eznlz0TF-IC&oi=fnd&pg=PP9&ots=shoJ1029Jc&sig=wZ2khjtK5Gf468MmMZ-xOxepr1M&redir_esc=y#v=onepage&q&f=false)

[4] https://en.wikipedia.org/wiki/Gradient_descent
