Welcome to the DeNoGAP_v2 Tutorial

## **1. INSTALLATION**

**#### Perquisites required ####**

- Installation of DeNoGAP2 pipeline and programs used within it requires Miniconda2 & Python2.7 to be installed on the system.

- Download & install Minicona2 for Python2.7 on your system from here [Miniconda](https://conda.io/miniconda.html)

- Miniconda installer for Mac users: [Miniconda (MacOS)](https://repo.continuum.io/miniconda/Miniconda2-latest-MacOSX-x86_64.sh)

- Miniconda installer for Linux users: [Miniconda (Linux)](https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh)

- Run following commands to install miniconda2:

`mkdir miniconda2`<br>
`cd miniconda2`<br>
`wget https://repo.continuum.io/miniconda/Miniconda2-latest-<OS>.sh`<br>
`sh Miniconda2-latest-<OS>.sh`

**### Instructions to setup & install DeNoGAP2 ####**

- Create a conda environment for DeNOGAP2

`conda create --name denogap2`<br>

- Add channels for installing required programs & packages

`conda config --add channels defaults`<br>
`conda config --add channels conda-forge`<br>
`conda config --add channels bioconda`<br>

**### Install required programs and supporting packages in DeNoGAP2 conda environment**

`conda install --name denogap2 python=2.7`<br>
`conda install --name denogap2 biopython hmmer blast mcl scipy sqlite mafft psutil`<br>

***

## **2. How to run DeNoGAP pipeline**

- Activate DeNoGAP2 Conda environment:

`source activate denogap2`<br>

- Run Commands:

To see help for running DeNoGAP type following command:

`python denogap_hmm.py -h`




