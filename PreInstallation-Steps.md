Prerequisites
-------------
lbzip
gcc
[ProvBook](https://github.com/Sheeba-Samuel/provenancebook)

Install conda and anaconda environments for the following python versions
```bash
conda create -n raw27 python=2.7 -y
conda activate raw27
pip install --upgrade pip
pip install pipenv
pip install -r requirements/dev.txt
conda deactivate
```

```bash
conda create -n py27 python=2.7 anaconda -y
conda activate py27
pip install --upgrade pip
pip install pipenv
pip install -r requirements/dev.txt
conda deactivate
```

```bash
conda create -n raw35 python=3.5 -y
conda activate raw35
pip install --upgrade pip
pip install pipenv
pip install -r requirements/dev.txt
conda deactivate
```

```bash
conda create -n py35 python=3.5 anaconda -y
conda install -y appdirs atomicwrites keyring secretstorage libuuid navigator-updater prometheus_client pyasn1 pyasn1-modules spyder-kernels tqdm jeepney automat constantly anaconda-navigator
conda activate py35
pip install --upgrade pip
pip install pipenv
pip install -r requirements/dev.txt
conda deactivate
```

```bash
conda create -n raw36 python=3.6 -y
conda activate raw36
pip install --upgrade pip
pip install pipenv
pip install -r requirements/dev.txt
conda deactivate
```

```bash
conda create -n py36 python=3.6 anaconda -y
conda activate py36
conda install -y anaconda-navigator jupyterlab_server navigator-updater
pip install --upgrade pip
pip install pipenv
pip install -r requirements/dev.txt
conda deactivate
```

```bash
```


