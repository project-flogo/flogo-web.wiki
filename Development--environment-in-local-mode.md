# Setup Environment
This document introduces how to setup your develop environment

## Prerequisites
- git
- Docker for Mac or Windows or Linux (https://www.docker.com) 1.12.0-rc4-beta20 or later
- GO Lang 1.7 - Download it from here https://golang.org/dl/ and install and install as shown here https://golang.org/doc/install 
- GB - Follow instructions from here: https://getgb.io 
- Node JS 6.4.0 - Download it from here https://nodejs.org/en/download/releases/ 

## Make sure you have access to source code
Make sure you have git access for following repositories:

1. [flogo-cli](https://github.com/TIBCOSoftware/flogo-cli.git)
2. [flogo-contrib](https://github.com/TIBCOSoftware/flogo-contrib.git)
3. [flogo-services](https://github.com/TIBCOSoftware/flogo-services.git)
4. [flogo-lib](https://github.com/TIBCOSoftware/flogo-lib.git)
5. [flogo-web](https://github.com/TIBCOSoftware/flogo-web.git)
5. [flogo-cicd](https://github.com/TIBCOSoftware/flogo-cicd.git)

## Get the source code

After you get git access, clone the [flogo-web repository](https://github.com/TIBCOSoftware/flogo-web.git)
and the [flogo-cicd repository](https://github.com/TIBCOSoftware/flogo-cicd.git)

```sh
git clone https://github.com/TIBCOSoftware/flogo-web.git
git clone https://github.com/TIBCOSoftware/flogo-cicd.git
```

## Setup the run environment

Open a terminal and run the following command replacing the actual path where you cloned the flogo-web repository. This will tell the start script where to look for the source code.

```sh
export FLOGO_WEB_DEV_ROOT=<path where you cloned flogo-web>
```

Example:
```sh
export FLOGO_WEB_DEV_ROOT=/home/user/projects/flogo-web
```

You can add the export sentence to your profile to avoid manually executing it each time you open a terminal. 

# Run the application

1. `cd` to the directory where you cloned the [flogo-cicd repository](https://github.com/TIBCOSoftware/flogo-cicd.git) or clone it if you haven't already.
1. Run
```sh
cd ./docker/flogo-web/start.sh
```

Application and services will be started, when you see the following banner in the console flogo will be ready to be used in your browser:

```
=============================================================================================
[success] open http://localhost:3010 or http://localhost:3010/_config in your browser
=============================================================================================
```

You can add an alias to your profile for easier flogo start, for example:

```sh
alias fg-dev="bash <path where you cloned flogo-cicd>/docker/flogo-web/start.sh"
```

# Known issues

## node-gyp / pouchdb / leveldown installation issues during start.sh execution

Follow: https://github.com/nodejs/node-gyp#installation
