### Instructions for Deploying Software Stack

- Make sure SSH key from Piz-Daint account is added to bbpcode and SSH config is in place:

```
$ cat ~/.ssh/config

Host bbpcode.epfl.ch
    HostName bbpcode.epfl.ch
    User GASPER_USERNAME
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

# Copy configurations
mkdir -p $SPACK_ROOT/etc/spack/defaults/cray/
cp $SPACK_ROOT/sysconfig/daint/* $SPACK_ROOT/etc/spack/defaults/cray/

# Directory for deployment
export SOFTS_DIR_PATH=$DEPLOYMENT_HOME/install

module swap PrgEnv-cray PrgEnv-intel
module load daint-mc

spack spec -Il neurodamus@hippocampus~coreneuron~syntool %intel
spack install --keep-stage  --log-format=junit --log-file=install.xml neurodamus@hippocampus~coreneuron~syntool %intel

chmod -R ugo-w $DEPLOYMENT_HOME

cd $BASE_DIR
rm modules
ln -s $DEPLOYMENT_HOME/install/modules/tcl/cray-cnl6-haswell modules
```

- Notify user for new deployed modules
```
 export MODULEPATH=$MODULEPATH:/apps/hbp/ich002/hbp-spack-deployments/modules
```