# Installing Ubuntu
## This document will be laying out a guide on how to install the Ubuntu Operating System on a virtual machine (VM).

![Ubuntu](https://pbs.twimg.com/profile_images/1117820653/5ttls5.jpg.png) 

### Get the latest version of Ubuntu.
Go to the Ubuntu web page and download the latest version of [Ubuntu](https://www.ubuntu.com/download/desktop). You will most likely want to download the LTS version, which stands for "long term support". Current version is **16.04.2**.

### Choosing a virtual machine.
The next step is to download and install your choice of Virtual Machine. There are many different VM's out there. I recommend using [VirtualBox](https://www.virtualbox.org/), but for this tutorial, we will be using [Hyper-V](https://en.wikipedia.org/wiki/Hyper-V). 

Once you install the VM, you are going to install your Ubuntu image file into the VM. 

Some key **notes:** make sure that you allocate _at least_ the recommended memory requirements for Ubuntu to run. 
* Min. RAM alloaction: 4096MB
* Recommended Hard Drive Space: 10-20 GB.

### Creating a new Virtual Machine.
Once you have downloaded and installed your Virtual Machine software, it's time to install the Ubuntu disc image that we downloaded previously. **Note:** from this time forward, I will be referring to these steps as if you have Hyper-V as your VM. Other VM's should operate similarly:

* Click on "New" and then in the drop down, select "Virtual Machine..."
![](https://raw.githubusercontent.com/ChrisLNash/ITC236-Intro-to-unix/master/Capture.PNG)

* Give a name for your  new virtual machine, and select where you would like this machine to be located on your system. Click "Next".
![](https://github.com/ChrisLNash/ITC236-Intro-to-unix/blob/master/Capture1.PNG?raw=true)

* Make sure you click Generation 1. Click "next".
![](https://github.com/ChrisLNash/ITC236-Intro-to-unix/blob/master/Capture2.PNG?raw=true)

* Tell it how much RAM you would like to allocate. **4096MB** Minimum is recommended, though 2048MB will work. Click "next".
![](https://github.com/ChrisLNash/ITC236-Intro-to-unix/blob/master/Capture3.PNG?raw=true)

* If you would like to have access to the internet, click on the drop down menu and select "Ext". If you do not wish/ nor need internet, do not worry about this step. "click next".
![](https://github.com/ChrisLNash/ITC236-Intro-to-unix/blob/master/Capture4.PNG?raw=true)

* Next, choose where you would like your new virtual machine to sit in your system, and establish how much disc space should be camped for your VM. I recommend at least 10GB of Hard Disc Space. Click "next". 
![](https://github.com/ChrisLNash/ITC236-Intro-to-unix/blob/master/Capture5.PNG?raw=true)

*At this point, you want to select the option that allows you select a disc image. select your Ubuntu disc image. Click "next" and then select "finish"
![](https://github.com/ChrisLNash/ITC236-Intro-to-unix/blob/master/Capture6.PNG?raw=true)




