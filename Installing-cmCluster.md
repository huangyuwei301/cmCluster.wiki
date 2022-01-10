# **Installing cmCluster**

## **Using container images**
Download the pre-built singularity images to the folder of cmCluster source code from:
```
mkdir sourcePath/singularity && cd sourcePath/singularity
```
Please contact us to get singularity images.

Turn into the work path of source code and input parameters (_absolute path of data input path, output path, run name and window size_) to create_cmCluster_sh.py to create shell code：
```
cd sourcePath
python3 create_cmCluster_sh.py -i inputDataPath -o outputDataPath -d runName -w 7
```

Run shell file to finish cmCluster:
```
nohup sh outputDataPath/runName/run_cmCluster.runName.sh > outputDataPath/runName/run_cmCluster.runName.log 2>&1 &
```

## **installing locally**
### **Installing pre-requisites**
1. Seurat
Download Seurat 2.3.4 and install it locally:
```
install.packages('/test/software/Seurat_2.3.4.tar.gz ', repos = NULL)
```
2. monocle
```
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("monocle")
```
3. rhdf5
```
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("rhdf5")
```
4. cellassign
```
install.packages("devtools")
devtools::install_github("Irrationone/cellassign")
```
5. scanpy
```
pip3 install scanpy
```
### **Run source code to finish cmCluster**
Then you can run cmCluster through source code directly. The original R code can be found under folder function_code.