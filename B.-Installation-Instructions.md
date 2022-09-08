## 0. Prerequisite installs:

**0.1** [[Download](https://www.anaconda.com/download)](https://www.anaconda.com/download) and install Anaconda (the current version at the time this wiki was written is 4.12.0) for your Operating System, and install it following the official instructions ([[Linux](https://docs.continuum.io/anaconda/install/linux/)](https://docs.continuum.io/anaconda/install/linux/), [[Windows](https://docs.continuum.io/anaconda/install/windows/)](https://docs.continuum.io/anaconda/install/windows/).

**0.2** Download and install [[git](https://git-scm.com/)](https://git-scm.com/), if writing commands in git is daunting for you, you can also use a graphical user interface [[extension](https://git-scm.com/downloads/guis)](https://git-scm.com/downloads/guis) to help you manage the commands.

**0.3** If your system has a [[GPU that supports CUDA](https://developer.nvidia.com/cuda-gpus)](https://developer.nvidia.com/cuda-gpus), install CUDA on your system first. Make sure that your Cuda version is the highest supported by the latest **PyTorch** libraries before installing Cuda [[here](https://pytorch.org/get-started/locally/)](https://pytorch.org/get-started/locally/). You can download the version you need from the official NVIDIA website: [https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads).

## 1. Clone repository:

**Before you start with the installation, decide if you are going to implement your own features that could benefit brains-py or any of its packages. If you are unsure about this, please contact either your University of Twente supervisor or one of the maintainers of this repository. If you are going to develop some code around brains-py please read the developer instructions before doing your installation. Feel free to create your own Github account and fork this repository. Once it is forked, you can clone it from your own fork, instead of this one. **

[[Clone](https://word2md.com/C:%5CData%5CSoftware%5CClone)](https://word2md.com/C:%5CData%5CSoftware%5CClone) the repositories you need. Depending on your needs, you can clone, and follow the installation, of one or more of the following packages (brains-py, brainspy-tasks, and brainspy-smg). More information about the packages can be found in the user instructions.

You might require to clone and install the packages from the official repository https://github.com/BraiNEdarwin, or from your own fork https://github.com/<your github username> . The main packages can be found in:

- [https://github.com/BraiNEdarwin/brains-py.git](https://github.com/BraiNEdarwin/brains-py.git)
- [https://github.com/BraiNEdarwin/brainspy-tasks.git](https://github.com/BraiNEdarwin/brainspy-tasks.git)
- [https://github.com/BraiNEdarwin/brainspy-smg.git](https://github.com/BraiNEdarwin/brainspy-smg.git)

If you are planning to add a new feature to this repository, please make sure that you have spoken on which branch it should be done.

## 2. Create and activate Anaconda environment

**2.1 Create** an environment (choose name, e.g. "bspy"):

``conda create -n bspy python==3.9.1``

**2.2. Activate** the environment:

``activate bspy``

## 3. Install brains-py package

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

## 4. Finishing Pytorch Installation

The installation of the **pytorch** package depends on the hardware you are using to run it, particularly if you are using GPU(s) or not (see [[link](https://pytorch.org/get-started/locally/)](https://pytorch.org/get-started/locally/)). You can find more information on the official PyTorch website. Remember that the supported version of PyTorch for brains-py is 1.11.0. Other versions might work as well, try them at your own risk. You can complete your installation running one of the following commands, depending on how is your computer:

- If you do **not** have a GPU, and only a CPU, then run this command:
  
  - ``conda install cpuonly -c pytorch``
    
- If you have a GPU with cuda 10.2, then run this command:
  
  - `conda install cudatoolkit=10.2 -c pytorch`
    
- If you have a GPU with cuda 11.3, then run this command:
  
  - `conda install cudatoolkit=11.3 -c pytorch`
    
  

To check whether CUDA works properly with Pytorch, launch Python from the activated environment 'bspy' and input the following:

&gt;&gt;&gt; ``import torch``

&gt;&gt;&gt; ``print(torch.cuda.is_available())``

It should return "True" if CUDA support is available.

## 5. Development environment

We recommend you to use the open source development environment of [[Visual Studio Code](https://code.visualstudio.com/download)](https://code.visualstudio.com/download) for python, which can be installed following the official [[guide](https://code.visualstudio.com/docs/setup/setup-overview)](https://code.visualstudio.com/docs/setup/setup-overview). For Ubuntu users, it is recommended to be installed using snap: ````sudo snap install --classic code````. We also recommend you to use an auto-formatter in order to follow PEP8. You can install several extensions that will help you with auto-formatting the code:

- Open your conda terminal and activate the environment (if you do not have it activated already): ````conda activate bspy-instr````
- Install the auto-formatter packages from pip:
  - ````pip install autopep8````
  - ````pip install flake8````
- From the same terminal, Open Visual Studio Code with the command: ````code````
- Go to the extensions marketplace (Ctrl+Shift+X)
- Install the following extensions:
  - Python (Microsoft)
  - YAML (Red Hat)
  - Python-autopep8 (himanoa)
  - cornflakes-linter (kevinglasson)
- On Visual Studio Code, press Ctrl+Shif+P and write "Open Settings (JSON)". The configuration file should look like this:
  - Note: If you are using windows, you should add a line that points to your flake8 installation: ````"cornflakes.linter.executablePath": "C:/Users/Your_user/AppData/Local/Continuum/anaconda3/envs/Scripts/flake8.exe"````

## 6. (Optional) Installation for computers using National Instruments

This expansion of the installation is meant to be for computers at the laboratories only. If you are a new student and want to get access to the computers that are connected to National Instruments, please request the guide for newcomers to one of the organisers of this repository (Available on the Teams Group for BRAINS as [[Newcomers guide to lab computers.docx](https://universiteittwente.sharepoint.com/:w:/r/sites/Brains-pyTestingDocumentation/Gedeelde%20documenten/General/Newcomers%20guide%20to%20lab%20computers%20MdJ_V2.docx?d=w1e4fc8b258184bf78418dd8d2ddb32f6&csf=1&web=1&e=WoUbEq)](https://universiteittwente.sharepoint.com/:w:/r/sites/Brains-pyTestingDocumentation/Gedeelde%20documenten/General/Newcomers%20guide%20to%20lab%20computers%20MdJ_V2.docx?d=w1e4fc8b258184bf78418dd8d2ddb32f6&csf=1&web=1&e=WoUbEq).

If there are no errors. The installation was successful. If there are errors, follow the troubleshooting of this wiki.

### 6.2 Installing National Instruments Drivers (Windows)

As further explained in the [[Introduction](https://github.com/BraiNEdarwin/brains-py/wiki/A.-Introduction)](https://github.com/BraiNEdarwin/brains-py/wiki/A.-Introduction), this repository has been created to support different combinations of National Instruments (NI) products. If you are installing this repository on a new hardware setup, from scratch, you will also need to [download](https://www.ni.com/nl-nl/support/downloads/software-products/download.labview.html#369643) install the drivers for the instruments. Particularly the NI-DAQmx. Although it is not strictly necessary, you can also [download](https://www.ni.com/nl-nl/support/downloads/software-products/download.labview.html#369643) and install Labview for Windows, Mac OS or Linux.

For this extended installation, **it is mandatory to have the latest version of NiDaQMX drivers installed** from the official website of National Instruments, as the python libraries are just a wrapper for their compiled libraries. If you are using a Windows operating system, you can simply [[download](https://www.ni.com/nl-nl/support/downloads/drivers/download.ni-daqmx.html)](https://www.ni.com/nl-nl/support/downloads/drivers/download.ni-daqmx.html) the drivers from their official website.

### 6.2.1 Checking the right installation of win32api in Windows systems

If you have an installation of a computer running National Instruments with windows, you can check if the win32api library was installed adequately as follows. Launching Python from the activated environment 'bspy' and input the following: 
&gt;&gt;&gt; `import win32api`

### 6.3 Installing National Instruments Drivers (Linux)

If you are using a Linux operating system, you need to compile the National Instruments driver packages yourself. You can find more information about which Linux distributions are supported [[here](https://www.ni.com/nl-nl/support/documentation/compatibility/17/ni-daqmx-base-and-linux---os-x-compatibility.html)](https://www.ni.com/nl-nl/support/documentation/compatibility/17/ni-daqmx-base-and-linux---os-x-compatibility.html). Follow these instructions, created by [[MRPT.org](https://www.mrpt.org/NI_DAQmx_Base_in_openSUSE_64bit)](https://www.mrpt.org/NI_DAQmx_Base_in_openSUSE_64bit), to compile the packages (on OpenSUSE).

#### 6.3.1 Prepare to build kernel sources

You need a few packages to compile NI’s kernel driver module. Open a console, and execute:

``sudo zypper in kernel-devel kernel-source kernel-syms``

Check which kernel module are you using

``uname -r``

Change the directory to the /usr/src/linux-[VERSION] directory, where [VERSION] corresponds to the currently running kernel version. Run the following, replacing [VERSION] as corresponds to your system:

```
sudo su
zcat /boot/symvers-[VERSION].gz > Module.symvers
make cloneconfig # Configure sources for kernel
make modules_prepare # Prepare the headers for compilation
```

#### 6.3.2 Install NI KAL

NI KAL is National Instruments’ Kernel Abstraction Layer (KAL). It is required before installing NI DAQmx Base or any other NI stuff.

- [[Download](https://www.ni.com/nl-nl/support/downloads/drivers/download.ni-kal.html#334223)](https://www.ni.com/nl-nl/support/downloads/drivers/download.ni-kal.html#334223) the latest version of NI KAL from the official website.
- Extract the .iso file, for example, right-clicking on it and selecting “Extract”.
- Say you have now NIKAL contents in ~/Downloads/NIKAL24. Open a console and run:
  - ``cd ~/Downloads/NIKAL24``
  - ``sudo ./INSTALL --nodeps``

Accept the license and confirm the target directory to finish the installation. Then, recompile the module kernel, with:

``sudo /usr/local/natinst/nikal/bin/updateNIDrivers``

Reboot your system. You can check that NI KAL has been installed correctly by running:

``sudo modprobe nikal``

``sudo lsmod | grep nikal``

You should see something like:

``nikal 93934 0``

#### 6.3.3 Install NI DAQmx Base

Installing DAQmx Base in a 64bit OS is not officially supported by NI, so a few extra steps are required. Here is the recipe:

- [[Download](https://www.ni.com/nl-nl/support/downloads/drivers/download.ni-daqmx-base.html#326059)](https://www.ni.com/nl-nl/support/downloads/drivers/download.ni-daqmx-base.html#326059) the latest Linux version of NI DAQmx Base
- Save the `nidaqmxbase-3.7.0.iso ` file, for example to `~/Downloads`.
- Open a console in the download directory and extract the ISO contents into a new directory named “DAQmx”:

```
mkdir DAQmx tmp
sudo mount -o loop nidaqmxbase-3.7.0.iso tmp
cp -r --no-preserve=ownership tmp/* DAQmx
sudo umount tmp
rm -fr tmp
```

- Before installing NVISA, patch the installation script as follows:

```
cd DAQmx/nivisa/
chmod u+w . INSTALL 
perl -p -i -e "s/RPMOpts=--nodeps/RPMOpts=\"--replacefiles --nodeps\"/g" INSTALL 
perl -p -i -e "s/RPMOpts=\"\"/RPMOpts=\"--replacefiles\"/g" INSTALL
```

- Now, we can run the INSTALL script as root and NIVISA will get installed:
  
  `` sudo ./INSTALL``
  
- Try running niiotrace with the following command: ``/usr/local/bin/niiotrace``
  If you see the following error:
  
  ``/usr/local/bin/niiotrace: error while loading shared libraries: libgcc_s.so.1: cannot open shared object file: No such file or directory``
  
  you can fix it by installing the missing libraries:
  
  ``sudo zypper in libgcc_s1-32bit libstdc++6-32bit libXinerama1-32bit Mesa-libGL1-32bit``
  
  Try running niiotrace and it should work now.
  
- Now we can install the rest of DAQmx Base packages"
  
  ``cd ~/Downloads/DAQmx/ sudo rpm -i nidaqmxbase-common-3.7.0-f0.i386.rpm sudo rpm --replacefiles -i nidaqmxbase-board-support-3.7.0-f0.i386.rpm sudo rpm -i nidaqmxbase-cinterface-3.7.0-f0.i386.rpm sudo rpm -i --replacefiles nidaqmxbase-usb-support-3.7.0-f0.i386.rpm``