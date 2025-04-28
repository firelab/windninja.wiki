# Creating a WindNinja Docker Image
## Get WindNinja Source
Clone the WindNinja source code to your local machine.

    git clone https://github.com/firelab/windninja.git 

## Install Docker
Install Docker on your system.

    sudo apt install docker.io

## Build the WindNinja Docker Image
_Note: The most up to date dockerfile is found in the master branch [here](https://github.com/firelab/windninja/blob/master/Dockerfile). Additionally, If you do not need OpenFOAM, remove lines [82-97](https://github.com/firelab/windninja/blob/master/Dockerfile#L82C1-L97C71)._

Navigate to the source directory and build the docker image. This will build the Docker image with the tag windninja:latest. See [Dockerfile](https://github.com/firelab/windninja/blob/master/Dockerfile) for more.

    cd ~/src/wind/windninja 
    docker build -t windninja:latest .   

After the build is complete, confirm the image is available. It will be listed as windninja.

    sudo docker images
    

## Run the WindNinja Docker Image
_Note: While the CLI works, the GUI will require additional configuration as it needs access to a display._

Run the docker image with bash enabled.    

    sudo docker run -it windninja /bin/bash

Ensure the CLI was built properly. For more information on using the CLI, see [here](https://ninjastorm.firelab.org/windninja/tutorials/CLI_instructions.pdf).

    WindNinja_cli

# Running WindNinja on an HPC Cluster
## Build Singularity Image
Convert the Docker image to a Singularity image

    singularity build windninja_latest.sif docker-daemon://windninja:latest

## 

