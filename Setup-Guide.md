## Getting Started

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
    * Go to Menu → Settings → Search

Turn on "Windows Subsystem for Linux":
Start Menu → Settings → Search for "Turn Windows features on or off".
From that menu, check the box next to "Windows Subsystem for Linux"

You'll need to reboot your computer now.

Go to the Microsoft Store, https://aka.ms/wslstore,
Click "Open" to launch the store.
Choose the Ubuntu distribution, and press "Get" and "Install" to download.

After the download is finished, press "Launch".
This will Open the WSL/Ubuntu terminal and Install Ubuntu on Windows.
You will be asked to choose a username & password.

You will probably want to "Pin" Ubuntu to your Start menu.
You can do this by searching for "Ubuntu" in your start menu, and then right clicking on the icon.

Make sure you are using wsl version 2

### Installing Elastic Beanstalk Command Line Interface