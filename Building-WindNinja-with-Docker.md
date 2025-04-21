## Get WindNinja Source
Clone the WindNinja source code to your local machine.

    git clone https://github.com/firelab/windninja.git 

## Install Docker
Install Docker on your system.

    sudo apt install docker.io

## Build the Docker Image
Navigate to the source directory and build the docker image. This will build the Docker image with the tag windninja:latest

    cd ~/src/wind/windninja 
    docker build -t windninja:latest .   

After the build is complete, confirm the image is available. It will be listed as windninja.

    sudo docker images
    

## Running the WindNinja Docker Image
_Note: While the CLI works, the GUI will require additional configuration as it needs access to a display._

Run the docker image with bash enabled.    

    sudo docker run -it windninja /bin/bash

Ensure the CLI was built properly. For more information on using the CLI, see [here](https://ninjastorm.firelab.org/windninja/tutorials/CLI_instructions.pdf).

    WindNinja_cli

## Running WindNinja Docker Image on HPC Cluster

I think we can have the information here as another section. Or we could include it elsewhere. My thoughts it you would explain converting the docker image to a singularity image, and some general guidelines to running it. 