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
 
## Example Slurm Script (windninja_minimal.sbatch)
This script dynamically handles the task distribution using a loop inside srun. 

```
#!/bin/bash
#SBATCH --job-name=WindNinja_Minimal
#SBATCH --output=windninja_%j.log
#SBATCH --error=windninja_%j.err
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=10
#SBATCH --mem-per-cpu=2000

# Variables
WINDNINJA_SIF="/mnt/store2/temp/windninja_latest.sif"
SHARED_STORAGE="/mnt/store2/temp/CONUS"
LOCAL_DIR="/data/Conus"
SCRIPT_DIR="/test"

# Prepare local directories
srun --exclusive mkdir -p ${LOCAL_DIR}
srun --exclusive mkdir -p ${SCRIPT_DIR}
srun --exclusive rsync -av --progress ${WINDNINJA_SIF} ${LOCAL_DIR}/
srun --exclusive bash -c "rsync -av --progress /mnt/store2/temp/run.sh /test/"
srun --exclusive bash -c "rsync -av --progress /mnt/store2/temp/base_cli.cfg /test/"
echo ".sif file and scripts copied to all compute nodes."

# Collect all folders into a task queue
task_queue=()
FOLDERS=(0 1 2 3)

for folder in "${FOLDERS[@]}"; do
    if [ -d "/mnt/store2/temp/CONUS/$folder" ]; then
        task_queue+=("$folder")
    fi
done

total_jobs=${#task_queue[@]}
echo "Total folders to process: $total_jobs"

# Process base-io directories using available nodes
running_jobs=0
job_index=0

while [ $job_index -lt $total_jobs ] || [ $running_jobs -gt 0 ]; do
    if [ $running_jobs -lt $((SLURM_NNODES * 4)) ] && [ $job_index -lt $total_jobs ]; then
        echo "Launching batch of 4 jobs..."
        for i in {0..3}; do
            if [ $job_index -lt $total_jobs ]; then
                folder="${task_queue[$job_index]}"
                echo "Assigning folder $folder to task $i"
                job_index=$((job_index + 1))

                srun --exclusive -N1 -n1 bash -c "
                    cp -r \"${SHARED_STORAGE}/${folder}\" \"${LOCAL_DIR}/\" &&
                    if [ ! -d \"${LOCAL_DIR}/${folder}\" ]; then
                        echo 'ERROR: Folder not found at ${LOCAL_DIR}/${folder}'; exit 1;
                    fi &&
                    singularity exec -B ${LOCAL_DIR}/${folder}:/output -B /test:/test ${LOCAL_DIR}/windninja_latest.sif /test/run.sh ${folder}
                " &

                ((running_jobs+=1))
            fi
        done
    else
        wait -n
        ((running_jobs-=1))
    fi
done
wait
echo "All tasks completed."

```

To run this script, use the command: 
```
sbatch windninja_minimal.sbatch
```

## Example Run Script (run.sh)
We need retain all SLURM environment variables and only unset specific ones if needed. For example, openFOAM will not work if the environment variables are not set each run. 

```
#!/bin/bash

# Arguments
FOLDER=$1

# Variables
OUTPUT_FOLDER="/output"
CONFIG_FILE="/test/base_cli.cfg"
MODIFIED_CONFIG="/test/base_cli_${FOLDER}.cfg"
LOG_FILE="${OUTPUT_FOLDER}/simulation.log"

# === Keep Essential Exports ===
export CPL_DEBUG=NINJAFOAM
source /opt/openfoam8/etc/bashrc
export OMPI_ALLOW_RUN_AS_ROOT=1
export OMPI_ALLOW_RUN_AS_ROOT_CONFIRM=1
export FOAM_USER_LIBBIN=/usr/local/lib/

# === SET UNSET Logic ===
SLURM_ENV=$(env | grep ^SLURM_)
unset $(env | grep ^SLURM_ | cut -d= -f1)

# Create output folder if it does not exist
mkdir -p ${OUTPUT_FOLDER}

# Substitute variables in base_cli.cfg (excluding wind_dir)
DEM_PATH="/output/dems_folder/dem0/dem0.tif"
sed \
  -e "s|\$dem_file|${DEM_PATH}|g" \
  -e "s|\$output_directory|${OUTPUT_FOLDER}|g" \
  ${CONFIG_FILE} > ${MODIFIED_CONFIG}

# Run WindNinja
echo "Starting WindNinja CLI run for folder ${FOLDER}..."
WindNinja_cli ${MODIFIED_CONFIG} > ${LOG_FILE} 2>&1
EXIT_CODE=$?

# Restore SLURM environment variables
export ${SLURM_ENV}

# Check if the run was successful
if [ $EXIT_CODE -eq 0 ]; then
    echo "WindNinja CLI run completed for folder ${FOLDER}."
else
    echo "WindNinja CLI run failed for folder ${FOLDER} with exit code $EXIT_CODE."
    exit 1
fi

# === Sync and Clean Up ===
start_time=$(date +%s)

rm -r "${LOCAL_DIR}/${FOLDER}/dems_folder/dem0/NINJA"* 2>/dev/null
cp -r "${LOCAL_DIR}/${FOLDER}/dems_folder/dem0/mass" "${SHARED_STORAGE}/${FOLDER}/dems_folder/dem0/"
cp -r "${LOCAL_DIR}/${FOLDER}/dems_folder/dem0/momentum" "${SHARED_STORAGE}/${FOLDER}/dems_folder/dem0/"
cp -r "${LOCAL_DIR}/${FOLDER}/simulation.log" "${SHARED_STORAGE}/${FOLDER}/simulation.log"

end_time=$(date +%s)
echo "Syncing results back to shared storage after NINJAFOAM Directory Removal for folder ${FOLDER}... execution time = $((end_time - start_time)) seconds"

echo "Cleaning up local directory: ${LOCAL_DIR}/${FOLDER}"
rm -rf "${LOCAL_DIR}/${FOLDER}"
```

 
## Example Configuration File (base_cli.cfg)
This is a basic CLI configuration file for WindNinja.
```
# for the momentum solver, need to uncomment out momentum_flag. And do the following:
# otherwise, set any non $ symbol value to whatever you want, the $ symbol values will be replaced by the custom python script

num_threads                = 9
momentum_flag              = true
elevation_file             = $dem_file
initialization_method      = domainAverageInitialization
input_speed                = 5.0
input_speed_units          = mph
input_direction            = 0
input_wind_height          = 10.0
units_input_wind_height    = m
output_wind_height         = 10.0
units_output_wind_height   = m
mesh_resolution            = 120.0
units_mesh_resolution      = m
write_ascii_output         = true
output_path                = $output_directory
```