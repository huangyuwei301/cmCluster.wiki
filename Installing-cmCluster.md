# **Installing cmCluster**

## **Using container images**
Download the pre-built singularity images to the folder of cmCluster source code from:
```
mkdir sourcePath/singularity && cd sourcePath/singularity
wget
```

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
1. monocle
```
```
1. rhdf5
```
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("rhdf5")
```
1. cellassign
```
```
1. scanpy
```
```
### **Run source code to finish cmCluster**
Then you can run cmCluster through source code directly:
```
```