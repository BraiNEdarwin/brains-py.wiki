## 0. Prerequisite installs:

**0.1** [Download](https://www.anaconda.com/download) and install Anaconda (with python3 version) for your Operating System, and install it following the official instructions ([Linux](https://docs.continuum.io/anaconda/install/linux/), [Windows](https://docs.continuum.io/anaconda/install/windows/), or [Mac](https://docs.continuum.io/anaconda/install/mac-os/))

**0.2** Download and install [git](https://git-scm.com/), depending on your skills to use the command line of git, you can also use a graphical user interface [extension](https://git-scm.com/downloads/guis) to help you managing the commands.

**0.3** If your system has a [GPU that supports CUDA](https://developer.nvidia.com/cuda-gpus), install CUDA on your system first. Make sure that your cuda version is the highest supported by the latest **pytorch** libraries before installing cuda [here](https://pytorch.org/get-started/locally/). You can download the version you need from the official NVIDIA website: [https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads).

## 1. Clone repository:

**Before you start with the installation, decide if you are going to implement your own features that could benefit brains-py or any of its packages. If you are unsure about this, please contact either your University of Twente supervisor, or one of the maintainers of this repository. If you are going to develop some code around brains-py please read the developer instructions before doing your installation. Feel free to create your own github account and fork this repository. Once it is forked, you can clone it from your own fork, instead of this one. **

[Clone](https://word2md.com/C:%5CData%5CSoftware%5CClone) the repositories you need. Depending on your needs, you can clone, and follow the installation, of one or more of the following packages (brains-py, brainspy-tasks, and brainspy-smg). More information about the packages can be found in the user instructions. 

Depending on your needs, the installation of the packages might be from the official repository https://github.com/BraiNEdarwin, or from your own fork  https://github.com/<your  github username> . The main packages can be found in:

* [https://github.com/BraiNEdarwin/brains-py.git](https://github.com/BraiNEdarwin/brains-py.git)
* [https://github.com/BraiNEdarwin/brainspy-tasks.git](https://github.com/BraiNEdarwin/brainspy-tasks.git)
* [https://github.com/BraiNEdarwin/brainspy-smg.git](https://github.com/BraiNEdarwin/brainspy-smg.git)



## 2. Create and activate Anaconda environment

**1.1 Create** an environment (choose name, e.g. "bspy"):

``conda create -n bspy python``

**1.2. Activate** the environment:

``activate bspy``



## 3. Install Pytorch

Install the **pytorch** package on the environment you just created. The installation of the **pytorch** package depends on the hardware you are using to run it, particularly if you are using GPU(s) or not (see [link](https://pytorch.org/get-started/locally/)), for example:

``conda install pytorch torchvision cpuonly -c pytorch``

To check whether CUDA works properly with Pytorch, launch Python and input the following:

&gt;&gt;&gt; ``import torch``
&gt;&gt;&gt; ``print(torch.cuda.is_available())``

It should return "True" if CUDA support is available.



## 4. Install brains-py package

**3.1** go to the directory " **brains-py**", in the directory tree where you cloned the repository. Run the setup file. The setup file can be run with two flags: 'install' or 'develop'. If you intend to modify the code in any way in the future, perhaps adding a new feature, run the following command:

``python setup.py develop``

**If you are unsure about this, please contact one of the maintainers of this repository. If you intend to develop some code for this repository, please read carefully the developer instructions.**

If you are not planning to touch or modify the code of brains-py and you simply want to use it, you can run the following command:

``python setup.py develop``

**3.2** (Optional) If you require to install brainspy-tasks, go to the directory " **brainspy-tasks**" . Run the setup file with your custom flag:

``python setup.py install`` 
or 

``python setup.py develop``

**3.3** (Optional) If you require to install brainspy-smg, go to the directory " **brainspy-smg**". Run the setup file with your custom flag:

``python setup.py install``
or
``python setup.py develop``