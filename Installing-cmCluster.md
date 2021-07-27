# **Installing cmCluster**

## **Using container images**
Download the pre-built singularity images to the folder of cmCluster source code from:

```
mkdir sourcePath/singularity && cd sourcePath/singularity
wget
```

Turn into the work path of source code and input parameters (absolute path of data input path, output path, run name and window size) to create_cmCluster_sh.py to create shell code：

```
cd sourcePath
python3 create_cmCluster_sh.py -i inputDataPath -o outputDataPath -d runName -w 7
```

Run shell file to finish cmCluster:
```
nohup sh outputDataPath/runName/run_cmCluster.runName.sh > outputDataPath/runName/run_cmCluster.runName.log 2>&1 &
```

## **installing locally**
