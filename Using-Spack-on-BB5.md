## First time setup

```
git clone https://github.com/BlueBrain/spack.git
source spack/share/spack/setup-env.sh

mkdir -p $HOME/.spack/linux
cp spack/sysconfig/bb5/users/* ~/.spack/linux/

export SOFTS_DIR_PATH=$HOME/spack-softwares
```

To install neurodamus with plasticity model including coreneuron : 

```
spack install neurodamus@plasticity
```

If you want CoreNEURON compiled for KNL:

```
spack install neurodamus@plasticity ^coreneuron@plasticity +knl
```
