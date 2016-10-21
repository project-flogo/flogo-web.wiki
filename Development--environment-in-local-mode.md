# Setup Environment
This document introduces how to setup your develop environment

## Prerequisites
- git
- Docker for Mac or Windows or Linux (https://www.docker.com) 1.12.0-rc4-beta20 or later

## Make sure you have access to source code
Make sure you have git access for following repositories:

1. [flogo-web](https://github.com/TIBCOSoftware/flogo-web.git)
1. [flogo-cicd](https://github.com/TIBCOSoftware/flogo-cicd.git)

## Get the source code

After you get git access, clone the [flogo-web repository](https://github.com/TIBCOSoftware/flogo-web.git)
and the [flogo-cicd repository](https://github.com/TIBCOSoftware/flogo-cicd.git)

```sh
git clone https://github.com/TIBCOSoftware/flogo-web.git
git clone https://github.com/TIBCOSoftware/flogo-cicd.git
```

## Make sure you have the base and services docker images

The development environment depends on the flogo-base docker image and the flogo services images (flow-service and state-service), if you have access to reldocker you can pull the images `flogo/flogo-base`, `flogo/flow-service` and `flogo/state-service` and tag them as latest.

Otherwise follow the instructions in https://github.com/TIBCOSoftware/flogo-cicd using the private registry method and build only the following images (in the specified order):

1. flogo/flogo-base
1. flogo/go-builder
1. flogo/state-service
1. flogo/flow-service

Run `docker images` to make sure they were correctly built.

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
./docker/flogo-web/dev.sh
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

# Troubleshooting

## Run issues

Try deleting the `dist` folder inside your flogo-web cophy and start the application again.
