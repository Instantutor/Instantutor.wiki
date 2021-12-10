## Getting Started

### Setting up NPM and Node.js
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

