### Instructions for Using Software Stack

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

module load daint-mc cray-python/3.6.5.7 PyExtensions/3.6.5.7-CrayGNU-19.10

module use /apps/hbp/ich002/hbp-spack-deployments/softwares/25-03-2020/install/modules/tcl/cray-cnl7-haswell

# always load neuron module
module load neuron/7.8.0b

# load only relevant modules needed for your job
module load neurodamus-hippocampus/0.4

export HDF5_USE_FILE_LOCKING=FALSE
time srun special -NFRAME 1000 $HOC_LIBRARY_PATH/init.hoc -mpi
```

- Using py-bluepy or BluePyOpt

```bash
module load daint-mc cray-python/3.6.5.7 PyExtensions/3.6.5.7-CrayGNU-19.10
ii
module use /apps/hbp/ich002/hbp-spack-deployments/softwares/25-03-2020/install/modules/tcl/cray-cnl7-haswell

# always load neuron module
module load neuron/7.8.0b

# load only relevant modules needed for your job
module load py-bluepyopt/1.9.12
module load py-sonata-network-reduction/0.0.6
module load py-bluepy/0.14.6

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