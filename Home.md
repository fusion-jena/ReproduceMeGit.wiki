# ReproduceMeGit

ReproduceMeGit is a visualization tool for analyzing the reproducibility of Jupyter Notebooks. This will help repository users and owners to reproduce and directly analyze and assess the reproducibility of any GitHub repository containing Jupyter Notebooks. The tool provides information on the number of notebooks that were successfully reproducible, those that resulted in exceptions, those with different results from the original notebooks, etc. Each notebook in the repository along with the provenance information of its execution can also be exported in RDF with the integration of the ProvBook tool. This work is built on top of this [work](https://zenodo.org/record/2592524)

Demo
----
A video showing the use of ReproduceMeGit with an example is available [here](https://doi.org/10.6084/m9.figshare.12084393.v1)

Installation
-------------
Follow the pre-installation steps before running the following commands. Refer [Pre-Installation Steps](https://github.com/fusion-jena/ReproduceMeGit/wiki/PreInstallation-Steps) Page.

Setup Environment
```bash
cd ReproduceMeGit
```
Create Conda Environment
```bash
conda create -n raw38 python=3.8 -y
```
Activate the conda environment
```bash
conda activate raw38
```
```bash
pip install --upgrade pip
pip install pipenv
```
Install the requirements
```bash
pip install -r requirements/dev.txt
```
```bash
npm install
npm start
```
Open your browswer and go to http://localhost:5000/