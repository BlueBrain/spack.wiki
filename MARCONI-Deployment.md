### Instructions for Using Software Stack

- Run a simulation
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

- Usage of BluepyOpt
```
module purge
module load intel/pe-xe-2018--binary gnu/7.3.0
module load intelmpi/2018--binary
module load python/3.6.4

module use /marconi_work/HBP_CDP2_it/pkumbhar/HBP/marconi/25-03-2020/modules/tcl/linux-centos7-broadwell
module load neuron/7.8.0b py-bluepyopt/1.9.12 py-matplotlib/3.1.1

$ python
>>> import bluepyopt
```