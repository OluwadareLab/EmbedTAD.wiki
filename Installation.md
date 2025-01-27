## Installation
We provided GPU and CPU implementation of EmbedTAD. We recommand to use **Python 3.12** and the following packages with the mentioned version. We recommand to use Docker images from our remote repository.

### GPU
#### Required packages
We recommand to use Python 3.12 and the following packages with the mentioned version.

* cupy-cuda12x==13.3.0
* cugraph-cu12 --extra-index-url=https://pypi.nvidia.com
* pandas
* scipy==1.15.1
* scikit-learn==1.6.1
* tqdm==4.65.0
* seaborn==0.13.2

Optional: for converting *.hic/.cool* files into nXn matrix.
* hic-straw==1.3.1
* cooler==0.10.3

#### Pip
1. First clone the git repository
   ```
   git clone https://github.com/OluwadareLab/EmbedTAD.git
   cd EmbedTAD
   ```
2. Run the following command to install all the pip packages.
   ```
   python3 -m pip install -r requirements.txt
   ``` 

#### Conda
1. First clone the git repository
   ```
   git clone https://github.com/OluwadareLab/EmbedTAD.git
   cd EmbedTAD
   ```
2. Run the following command to create conda environment with all dependencies.
   ```
   conda env create -f environment.yml
   ``` 
3. Activate conda environment
   ```
   conda activate embedtad
   ```

#### Docker
1. You can build EmbedTAD docker image locally or you can pull form our remote Repository
    * Build image in local
        1. Clone git repository
        ```
        git clone https://github.com/OluwadareLab/EmbedTAD.git
        cd EmbedTAD
        ```
        2. Build docker image 
        ```
        docker build -t embedtad .
        ```
    * Clone image from remote
        1. Clone EmbedTAD image from our docker repository
        ```
        docker pull oluwadarelab/embedtad:latest
        ```
2. Run the EmbedTAD container and mount the present working directory to the container using 
   ```
   docker run -itd --gpus all --privileged -v ${PWD}:${PWD} --name embedtad embedtad:latest
   ```
3. Enter into EmbedTAD container using 
   ```
   docker exec -it embedtad bash
   ```
4. Install packages
   ```
   python3 -m pip install -r requirements.txt
   ```

### CPU
#### Required packages
We recommand to use Python 3.12 and the following packages with the mentioned version.

* pandas
* scipy==1.15.1
* scikit-learn==1.6.1
* tqdm==4.65.0
* seaborn==0.13.2
* networkx==3.4.2

Optional: for converting *.hic/.cool* files into nXn matrix.
* hic-straw==1.3.1
* cooler==0.10.3

#### Pip
1. First clone the git repository
   ```
   git clone https://github.com/OluwadareLab/EmbedTAD.git
   cd EmbedTAD
   ```
2. Run the following command to install all the pip packages.
   ```
   python3 -m pip install -r requirements.cpu.txt
   ``` 

#### Conda
1. First clone the git repository
   ```
   git clone https://github.com/OluwadareLab/EmbedTAD.git
   cd EmbedTAD
   ```
2. Run the following command to create conda environment with all dependencies.
   ```
   conda env create -f environment.cpu.yml
   ``` 
3. Activate conda environment
   ```
   conda activate embedtad_cpu
   ```

#### Docker
1. You can build EmbedTAD docker image locally or you can pull form our remote Repository
    * Build image in local
        1. Clone git repository
        ```
        git clone https://github.com/OluwadareLab/EmbedTAD.git
        cd EmbedTAD
        ```
        2. Build docker image 
        ```
        docker build -f Dockerfile.cpu -t embedtad:cpu .
        ```
    * Clone image from remote
        1. Clone EmbedTAD image from our docker repository
        ```
        docker pull oluwadarelab/embedtad:cpu
        ```
2. Run the EmbedTAD container and mount the present working directory to the container using 
   ```
   docker run -itd -v ${PWD}:${PWD} --name embedtad_cpu embedtad:cpu
   ```
3. Enter into EmbedTAD container using 
   ```
   docker exec -it embedtad_cpu bash
   ```
4. Install packages
   ```
   python3 -m pip install -r requirements.cpu.txt
   ```