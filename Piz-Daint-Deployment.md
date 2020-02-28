### Instructions for Deploying Software Stack

- Make sure SSH key from Piz-Daint account is added to bbpcode and SSH config is in place:

```
$ cat ~/.ssh/config

Host bbpcode.epfl.ch
    HostName bbpcode.epfl.ch
    User YOUR_GASPER_USERNAME
```

- Install simulation stack using script : 

```
#!/bin/bash
set -x
set -e

# Deployment directory
BASE_DIR=/apps/hbp/ich002/hbp-spack-deployments
DEPLOYMENT_HOME=$BASE_DIR/softwares/$(date '+%d-%m-%Y')

mkdir -p $DEPLOYMENT_HOME
mkdir -p $DEPLOYMENT_HOME/sources
mkdir -p $DEPLOYMENT_HOME/install

export HOME=$DEPLOYMENT_HOME

# Clone spack repository
cd $DEPLOYMENT_HOME/sources
[[ -d spack ]] || git clone https://github.com/BlueBrain/spack.git

# Setup environment
export SPACK_ROOT=`pwd`/spack
export PATH=$SPACK_ROOT/bin:$PATH
source $SPACK_ROOT/share/spack/setup-env.sh

chmod -R ugo+w $DEPLOYMENT_HOME
# Copy configurations
mkdir -p $SPACK_ROOT/etc/spack/defaults/cray/
cp $SPACK_ROOT/sysconfig/daint/* $SPACK_ROOT/etc/spack/defaults/cray/

# Directory for deployment
export SOFTS_DIR_PATH=$DEPLOYMENT_HOME/install

module swap PrgEnv-cray PrgEnv-intel
module load daint-mc

spack spec -Il neurodamus-neocortex+coreneuron %intel ^python@2.7.15 ^synapsetool%gcc
spack install --keep-stage neurodamus-neocortex+coreneuron %intel ^python@2.7.15 ^synapsetool%gcc
spack install --keep-stage neurodamus-hippocampus+coreneuron %intel ^python@2.7.15 ^synapsetool%gcc

spack spec -Il neuron~mpi ^python@3.6.5
spack install --keep-stage -v neuron~mpi ^python@3.6.5

ln -s $DEPLOYMENT_HOME/install/modules/tcl/cray-cnl6-haswell $DEPLOYMENT_HOME/modules
chmod -R ugo-w $DEPLOYMENT_HOME

cd $BASE_DIR
rm modules
ln -s $DEPLOYMENT_HOME/install/modules/tcl/cray-cnl6-haswell modules
```

- Notify user for new deployed modules


#### Sample Job Script

To test small circuit target, you can use:

```bash
#!/bin/bash -l
#SBATCH --job-name="test sim"
#SBATCH --time=00:30:00
#SBATCH --nodes=1
#SBATCH --ntasks-per-core=1
#SBATCH --ntasks-per-node=36
#SBATCH --cpus-per-task=1
#SBATCH --partition=debug
#SBATCH --constraint=mc
#SBATCH --output=simout-%j.log
#SBATCH --error=simout-%j.log
#SBATCH --mail-user=user.name@company.com
#SBATCH --mail-type=ALL

export MODULEPATH=/apps/hbp/ich002/hbp-spack-deployments/modules:$MODULEPATH
module swap PrgEnv-cray PrgEnv-intel
module load neurodamus-hippocampus/0.4/intel neuron/7.8.0b/intel cray-python/2.7.15.7

export HDF5_USE_FILE_LOCKING=FALSE
time srun special -NFRAME 1000 $HOC_LIBRARY_PATH/init.hoc -mpi
```

#### Using py-bluepy or BluePyOpt

To use bluepy module, you can do:

```bash
export MODULEPATH=/apps/hbp/ich002/hbp-spack-deployments/modules:$MODULEPATH
module swap PrgEnv-cray PrgEnv-intel
module load daint-mc
module load cray-python/2.7.15.7 py-bluepy/0.14.5/gcc py-bluepyopt/1.6.56/gcc PyExtensions/2.7.15.7-CrayGNU-19.10 neuron/7.8.0b/gcc

$ python
>>> import bluepy
>>> import pandas
>>> import bluepyopt
```


### Visualisation stack deployment on Piz Daint



Emsim is deployed as an AppImage:
```/apps/hbp/ich002/hbp-visualisation-deployements/emsim/startEmsim.sh```

Brayns is composed of two components: braynsService (backend) and webbrayns (web frontend):
```/apps/hbp/ich002/hbp-visualisation-deployements/brayns/cnr/brayns.sbatch```