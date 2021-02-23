### List of latest packages deployed

- neurodamus-hippocampus/1.4.1-3.2.0
- neuron/8.0a
- py-neurodamus/2.4.0
- py-bluepy/0.16.0
- py-bluepyopt/1.9.37
- py-sonata-network-reduction/0.1.0
- py-bglibpy/4.4.20
- psp-validation/0.3.2
- emsim/1.0.1

### Instructions for Using Software Stack

- Make sure SSH key from Piz-Daint account is added to bbpcode and SSH config is in place:	

```	
$ cat ~/.ssh/config	
Host bbpcode.epfl.ch	
    HostName bbpcode.epfl.ch	
    User GASPER_USERNAME	
```	

- Run a simulation with small circuit target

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
#SBATCH --account=ich002

module swap PrgEnv-cray PrgEnv-intel
module load daint-mc cray-python/3.8.2.1 PyExtensions/python3-CrayGNU-20.08
module swap intel/19.1.1.217 intel/19.0.1.144
module use /apps/hbp/ich002/hbp-spack-deployments/softwares/12-02-2021/install/modules/tcl/cray-cnl7-haswell

# load only relevant modules needed for your job
module load neurodamus-hippocampus/1.4.1-3.2.0 py-neurodamus/2.4.0

# Avoid warnings during execution
export PMI_NO_FORK=1
export PMI_NO_PREINITIALIZE=1
export PMI_MMAP_SYNC_WAIT_TIME=300
export HDF5_USE_FILE_LOCKING=FALSE
export NEURON_INIT_MPI=1

# Run the simulation with neurodamus py 
time srun special -NFRAME 1000 -mpi -python $NEURODAMUS_PYTHON/init.py

```

- Using py-bluepy or BluePyOpt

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
#SBATCH --account=ich002

module load daint-mc cray-python/3.8.2.1 PyExtensions/python3-CrayGNU-20.08
module load intel/19.0.1.144

module use /apps/hbp/ich002/hbp-spack-deployments/softwares/27-10-2020/install/modules/tcl/cray-cnl7-haswell

# always load neuron module
module load neuron/8.0a

# load only relevant modules needed for your job
module load py-bluepyopt
module load py-sonata-network-reduction
module load py-bluepy
module load psp-validation

# Avoid warnings during execution
export PMI_NO_FORK=1
export PMI_NO_PREINITIALIZE=1
export PMI_MMAP_SYNC_WAIT_TIME=300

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