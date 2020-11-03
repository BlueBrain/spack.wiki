### List of latest packages deployed

- neurodamus-hippocampus/1.0
- neurodamus-neocortex/1.0
- neurodamus-mousify/1.0
- neuron/7.9.0a
- py-neurodamus/2.0.0
- py-bluepy/0.14.14
- py-bluepyopt/1.9.37
- py-sonata-network-reduction/0.1.0

### Instructions for Using Software Stack

- Make sure SSH key from JUDOR account is added to bbpcode and SSH config is in place:	

```	
$ cat ~/.ssh/config	
Host bbpcode.epfl.ch	
    HostName bbpcode.epfl.ch	
    User GASPER_USERNAME	
```	

- Run a simulation with small circuit target

```bash
#!/bin/bash -l
#SBATCH --nodes=100
#SBATCH --ntasks-per-node=24
#SBATCH --job-name=test-hippo-cluster
#SBATCH --time=6:00:00
#SBATCH --partition=batch
#SBATCH --mail-user=email
#SBATCH --mail-type=ALL
#SBATCH --account=icei-hbp-2020-0001

module purge
module load Intel/2019.5.281-GCC-8.3.0 IntelMPI/2019.6.154 HDF5
module use /p/project/icei-hbp-2020-0001/software-deployment/HBP/jusuf/29-10-2020/modules/tcl/linux-centos7-zen

# load only relevant modules needed for your job
module load neurodamus-hippocampus/1.0

time srun special -NFRAME 1000 $HOC_LIBRARY_PATH/init.hoc -mpi

# Run the simulation with neurodamus py instead
module load py-bluepy # h5py
module load py-neurodamus

srun neurodamus BlueConfig
```

- Using py-bluepy or BluePyOpt

```bash
module load Python/3.6.8
module load SciPy-Stack/2019a-Python-3.6.8

module use /p/project/icei-hbp-2020-0001/software-deployment/HBP/jusuf/29-10-2020/modules/tcl/linux-centos7-zen

# always load neuron module
module load neuron/7.9.0a

# load only relevant modules needed for your job
module load py-bluepyopt
module load py-sonata-network-reduction
module load py-bluepy

$ python
>>> import bluepy
>>> import pandas
>>> import bluepyopt
```