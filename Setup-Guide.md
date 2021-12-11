## Getting Started

### Installing git and cloning the repository

To start development you must first clone the repository from Github. To contribute message any members of the team like, Samyuth Sagi (sagiwaffles#8497) on discord so you can be added to the Github Organization. Once you are added you can contribute directly to this repository

You could alternatively fork the repository to work on changes before being added and to have your own copy. To do this go to the [home page](https://github.com/Instantutor/Instantutor) of this repository, and click the Fork button in the top right corner (you can actually do that from here directly if you would like).

Once you have done either of these steps the next thing you need to do is download git. To do so follow the instructions [here](https://git-scm.com/downloads).

Finally clone the repository (read more about what this means [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)):
```
git clone https://github.com/Instantutor/Instantutor.git
```

### Setting up NPM and Node.js

Node.js is a core requirement for development as it is needed to get started with the front or backend

First check if you have npm (node package manager) and node.js by running the following commands in the terminal:
```
npm -v
node -v
```

If you do not get the version numbers as output:
* On windows
    1. Go to the installation page for Node.js **[here](https://nodejs.org/en/download/)**
    2. Click on the installer you download and follow the setup wizard
* If you are on mac or ubuntu
    1. Run the following to download nvm which is a version manager for node:
``
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
``
    2. Run the following to install node:
``
nvm install node
``
* Run the commands listed at the begging to verify that you have the correct versions of 

### Installing the dependencies

Once you have setup npm and Node.js you must install the dependencies for the front end and backend before you can run. Navigate to wherever your directory is in the command line using ``cd``.

Once you are in the Instantutor directory run the following commands in the terminal to install the dependencies for the backend:
```
cd server
npm install
```

Do the same for the front end. Navigate back to the root directory using ``cd ..`` and run the following:
```
cd client
npm install
```

## Advanced

### Installing Virtual Box and Ubuntu

If you would like to test some of the more complicated technologies in an isolated environment you can install Ubuntu which is a Linux distribution on Virtual Box which runs virtual machines on your computer. Virtual machines are like digital computers that run within your machine and you can install any operating system you choose though for the purposes of this application it is recommended you work with Ubuntu 20.04 or Ubuntu 18.04 which are stable versions of Ubuntu with long term support.

To install virtual box follow the instructions in this [wikihow](https://www.wikihow.com/Install-VirtualBox) article.

To install Ubuntu on Windows follow [this guide](https://www.psychocats.net/ubuntu/virtualbox) and on Mac follow [this guide](https://www.simplehelp.net/2015/06/09/how-to-install-ubuntu-on-your-mac/).

Once you are finished installing Virtual Box you might find that the virtual machine is not as fast as you desire. One tip you can use for this is to alter the settings on your virtual machine. You can for example dedicate more cores to the machine. To do this:
1. Click on your virtual machine in the Virtual Box manager
2. Open the settings menu and navigate to system
3. Go to the processor tab and increase the amount of cores (generally up to half is what you should limit it to)

There are a number of other things you can do to improve your experience with Virtual Box like increasing the resolution if you so desire but generally it is recommended you get good with the command line rather than rely on the user interface. To learn how to better use the bash terminal in Ubuntu you can get started [here](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview).

### Installing Windows Subsystem for Linux (Windows Users)

This section only applies to Windows users who would prefer not to use Virtual Box. Windows unfortunately does not support a lot of the development software we are working with in this project natively so Linux is a must if you are going beyond the basic development of the front end and API. To install WSL follow these instructions:

1. Check that you have Windows 10, Version 1709 (2017 Fall Creators Update) or later
    * Go to Start Menu → Settings → System → About
    * Under the "Windows specification" section, look for the "Version"
2. Enable WSL
    * Go to Menu → Settings and search for turn windows features on or off
    * Check the box next to Windows Subsystem for Linux
    * Reboot the computer now
3. Install Ubuntu from the Microsoft Store
    * Launch the Microsoft Store application
    * Choose an Ubuntu distribution, press "Get" and "Install" to install
4. Press "Launch" after the download is finished
    * Opens WSL/Ubuntu terminal and install Ubuntu on Windows
    * Choose a username and password
5. Switch to WSL version 2
    * Open windows power shell
    * Run ``wsl --set-default-version 2``

Again to get familiar with Linux you can start [here](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview).

### Installing Elastic Beanstalk Command Line Interface

The elastic beanstalk command line interface (EB CLI) is a very useful interface for deploying the application to AWS Elastic Beanstalk. Luckily there is very good documentation on installing this very powerful tool. You can simply follow the instructions from Elastic Beanstalk [here](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html#eb-cli3-install.scripts)