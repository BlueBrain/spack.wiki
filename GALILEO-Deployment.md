### Instructions for Using Software Stack

- Usage of BluepyOpt
```
module purge
module load intel/pe-xe-2018--binary gnu/7.3.0
module load intelmpi/2018--binary
module load python/3.6.4

module use /gpfs/work/HBP_CDP21_it_1/pkumbhar/HBP/galileo/25-03-2020/modules/tcl/linux-centos7-broadwell
module load neuron/7.8.0b py-bluepyopt/1.9.12 py-matplotlib/2.2.3

$ python
>>> import bluepyopt
```