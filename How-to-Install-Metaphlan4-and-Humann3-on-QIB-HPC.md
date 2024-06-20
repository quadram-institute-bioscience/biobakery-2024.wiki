## Prerequisites
- Conda (Miniconda or Anaconda): How to install on linux [instructions](https://conda.io/projects/conda/en/latest/user-guide/install/linux.html)
- Python 3.7 or higher
- Access to the internet for downloading packages and databases.

## Installing MetaPhlAn 4

### Using conda

1. **Login to software node (only required for HPC)**:
    ```sh
    ssh software23
    ```
2. **Install conda** (if not already installed)[instructions](https://conda.io/projects/conda/en/latest/user-guide/install/linux.html)
    ```sh
    mkdir -p ~/miniconda3
    wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
    bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
    rm -rf ~/miniconda3/miniconda.sh
    
    ## initialize your newly-installed Miniconda
    ~/miniconda3/bin/conda init bash
    
    ## If installing on HPC run
    source ~/.bashrc
    ```
3. **Create a conda environment for MetaPhlAn 4**:
    ```sh
    conda create -y -n metaphlan4_env python=3.8
    conda activate metaphlan4_env
    ```

4. **Install MetaPhlAn 4 using conda**:
    ```sh
    ## On Linux-Virtual machine (VM)
    conda install -c bioconda -c conda-forge metaphlan -y

    ## On HPC software node
    mkdir -p /hpc-home/tiwari/miniconda3/envs/
    metaphlan4_env/lib/R/library
    chmod u+w /hpc-home/tiwari/miniconda3/envs/metaphlan4_env/lib/R/library
    conda install -c bioconda -c conda-forge metaphlan -y
    ```
5. **To test installtion:**
    ```sh
    metaphlan --version
    ```
# Installing HUMAnN 3.0

### Using conda

1. **Login to software node (only required for HPC)**:
    ```sh
    ssh software23
    ```
2. **Install conda** (if not installed).

3. **Create a conda environment for HUMAnN 3.0**:
    ```sh
    conda create -y -n humann3_env python=3.8
    conda activate humann3_env
    conda config --add channels defaults
    conda config --add channels bioconda
    conda config --add channels conda-forge
    conda config --add channels biobakery
    ```

4. **Install HUMAnN 3 using conda**:
    ```sh
    ## On Linux-Virtual machine (VM)
    conda install -y -c biobakery humann

    ## On HPC software node
    mkdir -p /hpc-home/tiwari/miniconda3/envs/humann3_env/lib/R/library
    chmod u+w /hpc-home/tiwari/miniconda3/envs/humann3_env/lib/R/library
    conda install -y -c biobakery humann
    ```
5. **To test installation:**
    ```sh
    humann --version
    humann_test
    ```