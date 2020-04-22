#### Make sure SSH key from MARCONI account is added to bbpcode and SSH config is in place:

```
$ cat ~/.ssh/config

Host bbpcode.epfl.ch
    HostName bbpcode.epfl.ch
    User GASPER_USERNAME
```
### Instructions for Using Software Stack

- Run a simulation with small circuit target
```
#!/bin/bash
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=68
#SBATCH -A HBP_CDP2_it_0
#SBATCH --time=2:00:00
#SBATCH --mem=86000
#SBATCH -p knl_usr_prod
#SBATCH --mail-type=ALL
#SBATCH --mail-user=user.user@gmail.com
#SBATCH --constraint=cache

module purge
module load intel/pe-xe-2018--binary gnu/7.3.0
module load intelmpi/2018--binary
module load python/3.6.4

module use /marconi_work/HBP_CDP2_it/pkumbhar/HBP/marconi/25-03-2020/modules/tcl/linux-centos7-broadwell
module load neuron/7.8.0b py-bluepyopt/1.9.12 py-matplotlib/3.1.1

module load neurodamus-hippocampus

cd /marconi_work/HBP_CDP2_it/pkumbhar/test-july-2018
mpirun special -mpi -NFRAME 1000 $HOC_LIBRARY_PATH/init.hoc
```

#### Why we need to use `--dirty` option on Marconi?

Typically we specify external packages in packages.yaml with modules. Marconi has some old module version which Spack can't automatically detect. For Python, NEURON detects libraries from /usr/lib even if we specify correct python on configure line. There are three options:

* Install new module version that is compatible with Spack
* Load (python) modules and build packages with --dirty option
* Disable python support in NEURON (which is ok for hippocampus)

We are using second options which is ok (if use properly)

#### Install simulation stack

```
#!/bin/bash
set -x
set -e

# Deployment directory
date=$(date '+%d-%m-%Y')

DEPLOYMENT_HOME=/marconi_work/HBP_CDP2_it/pkumbhar/HBP/marconi/$date
mkdir -p $DEPLOYMENT_HOME
mkdir -p $DEPLOYMENT_HOME/sources
mkdir -p $DEPLOYMENT_HOME/install

# Clone spack repository
cd $DEPLOYMENT_HOME/sources
[[ -d spack ]] || git clone https://github.com/BlueBrain/spack.git

# Setup environment
export SPACK_ROOT=`pwd`/spack
export PATH=$SPACK_ROOT/bin:$PATH
source $SPACK_ROOT/share/spack/setup-env.sh

# Copy configurations
mkdir -p $SPACK_ROOT/etc/spack/defaults/linux/
cp $SPACK_ROOT/sysconfig/marconi/* $SPACK_ROOT/etc/spack/defaults/linux/

# Setup directory for deployment
export SPACK_INSTALL_PREFIX=$DEPLOYMENT_HOME

# Clean environment and load python
module purge
module load env-knl
module load gnu/6.1.0
module load intel/pe-xe-2018--binary
module load intelmpi/2018--binary
module load python/2.7.12

# Install neurodamus
spack spec -I neurodamus-hippocampus+coreneuron
spack install --dirty neurodamus-hippocampus+coreneuron^coreneuron+knl

mkdir -p $DEPLOYMENT_HOME/../install && cd $DEPLOYMENT_HOME/../install
rm -f latest
ln -s $DEPLOYMENT_HOME/modules/tcl/linux-centos7-x86_64 latest

# Change permissions
chmod -R g+rx $DEPLOYMENT_HOME
```