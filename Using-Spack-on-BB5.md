## First time setup

```
git clone https://github.com/BlueBrain/spack.git
source spack/share/spack/setup-env.sh

mkdir -p spack/etc/spack/defaults/linux
cp spack/sysconfig/bb5/users/* spack/etc/spack/defaults/linux/

export SOFTS_DIR_PATH=$HOME/spack-softwares
```

To install neurodamus with plasticity model including coreneuron : 

```
spack install neurodamus@plasticity
```

### For Development 

First install neurodamus with spack
Second clone coreneuron and setup a local package that will be installed in same directory than your other packages
```
git clone https://github.com/BlueBrain/CoreNeuron.git
spack setup coreneuron@plasticity
mkdir build
cd build
../spconfig.py ..
make -j 8
make install
```

=> If the spack receipe is identical to the one required by neurodamus, then the hash identifier will be the same than previous coreneuron: your local coreneuron will replace previously installed one, and neurodamus will load dynamic library from there.



To install neurodamus with plasticity model including coreneuron for KNL: 

```
spack install neurodamus@plasticity ^coreneuron@plasticity +knl
```

To compile with O0 for debugging : 

```
spack install --keep-stage neurodamus@plasticity ^coreneuron@plasticity+debug ^neuron+debug
```

If you want CoreNEURON compiled for KNL:

```
spack install neurodamus@plasticity ^coreneuron@plasticity +knl
```
