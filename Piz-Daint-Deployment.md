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

spack spec -Il neurodamus@hippocampus~coreneuron~syntool %intel
spack install --keep-stage neurodamus@hippocampus~coreneuron~syntool %intel
spack install --keep-stage neurodamus-neocortex %intel
spack install --keep-stage neurodamus-hippocampus %intel

chmod -R ugo-w $DEPLOYMENT_HOME

#cd $BASE_DIR
#rm modules
#ln -s $DEPLOYMENT_HOME/install/modules/tcl/cray-cnl6-haswell modules
```

- Notify user for new deployed modules


#### Sample Job Script

To test small circuit target, you can use:

```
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

module swap PrgEnv-cray PrgEnv-intel
export MODULEPATH=/apps/hbp/ich002/hbp-spack-deployments/softwares/05-06-2019/install/modules/tcl/cray-cnl6-haswell:$MODULEPATH
module load neurodamus-hippocampus/0.2 cray-python/2.7.15.1

time srun special -NFRAME 1000 $HOC_LIBRARY_PATH/init.hoc -mpi
```