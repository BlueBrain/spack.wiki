### Instructions for Deploying Software Stack

- Make sure SSH key from JURECA account is added to bbpcode and SSH config is in place:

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

# pass the argument of partition
if [ "$1" == "" ]; then
    echo "Error : pass --cluster or --booster"
    exit 1
fi

system=

while [ "$1" != "" ]; do
    case $1 in
        -f | --cluster)         shift
                                system=cluster
                                ;;
        -i | --booster )        system=booster
                                ;;
        * )                     echo "Error : --cluster or --booster"
                                exit 1
    esac
    shift
done

set -e

# Deployment directory
DEPLOYMENT_HOME=$HOME/HBP/jureca-$system
mkdir -p $DEPLOYMENT_HOME
mkdir -p $DEPLOYMENT_HOME/sources
mkdir -p $DEPLOYMENT_HOME/install

# Clone spack repository
cd $DEPLOYMENT_HOME/sources
git clone https://github.com/BlueBrain/spack.git

# Setup environment
export SPACK_ROOT=`pwd`/spack
export PATH=$SPACK_ROOT/bin:$PATH
source $SPACK_ROOT/share/spack/setup-env.sh

# Copy configurations
mkdir -p $SPACK_ROOT/etc/spack/defaults/linux/
cp $SPACK_ROOT/sysconfig/jureca-$system/* $SPACK_ROOT/etc/spack/defaults/linux/

# Directory for deployment
export SOFTS_DIR_PATH=$DEPLOYMENT_HOME/install/$(date '+%d-%m-%Y')
mkdir -p $SOFTS_DIR_PATH

spack spec -I neurodamus@hippocampus~coreneuron
spack install --keep-stage -v neurodamus@hippocampus~coreneuron

cd $DEPLOYMENT_HOME/install
ln -s $(date '+%d-%m-%Y')/modules/tcl/linux-centos7-x86_64 latest
```

and invoke it as:

```
$ bash -x hbp-cluster.sh --booster  # for booster partition

# or

$ bash -x hbp-cluster.sh --cluster  # for cluster partition
```

- Notify user for new deployed modules
```
 export MODULEPATH=$MODULEPATH:$HOME/HBP/jureca-cluster/install/latest
# or
 export MODULEPATH=$MODULEPATH:$HOME/HBP/jureca-booster/install/latest
```

### Instructions for Using Software Stack

- Sample job script for knl/booster partition
```
#!/bin/bash
#SBATCH --nodes=100
#SBATCH --ntasks-per-node=68
#SBATCH --job-name=test-full
#SBATCH --time=12:00:00
#SBATCH --partition=largebooster
#SBATCH --mail-user=email
#SBATCH --mail-type=ALL

module purge all
module load Architecture/KNL
module load Intel
module load IntelMPI/2018.1.163
module load HDF5/1.8.19

export MODULEPATH=$MODULEPATH:$HOME/HBP/jureca-booster/install/latest
module load neurodamus/hippocampus

export I_MPI_DEBUG=5
srun --cpus-per-task=1 special -NFRAME 1024 $HOC_LIBRARY_PATH/init.hoc -mpi
```

- Sample job script for cpu/cluster partition

```
#!/bin/bash
#SBATCH --nodes=100
#SBATCH --ntasks-per-node=24
#SBATCH --job-name=test-hippo-cluster
#SBATCH --time=6:00:00
#SBATCH --partition=batch
##SBATCH --mail-user=email
#SBATCH --mail-type=ALL

module purge all
module load Architecture/Haswell
module load Intel
module load IntelMPI
module load HDF5

export MODULEPATH=$MODULEPATH:/homec/vsk25/vsk2514/HBP/jureca-cluster/install/latest
module load neurodamus/hippocampus

export I_MPI_DEBUG=5
srun --cpus-per-task=1 special -NFRAME 1024 $HOC_LIBRARY_PATH/init.hoc -mpi
```