# **cmCluster: A novel cell marker-based clustering and cell type identification method for scRNA-seq data**

cmCluster (cell marker-based clustering method) is a clustering method for single cell transcriptome analysis to adjust clusters based on the benchmark of general gene markers. The cell cluster that are more in line with the biological cell types will improve the accuracy of subsequent biological analysis, reduce artificial bias, and facilitate the comparison and analysis of multiple studies.

![pipeline](https://github.com/huangyuwei301/cmCluster/blob/main/cmCluster.png)

# **Quickstart**

See install for installation instructions with different choice.

You can download required mirrors of singularity and run cmCluster in your Linux system by shell commands as described in [using-container-images](https://github.com/huangyuwei301/cmCluster/wiki/Installing-cmCluster#using-container-images).

Or install required software in your own computer and run cmCluster through R commands directly.

Data preparation and input data production for cmCluster.

```
### 1. preprocess expression matrix from cellranger output and normalization
Rscript sourcePath/function_code/ori_seurat.R -i outputDataPath/runName/raw_data -o outputDataPath/runName/runName -s specias -p None

### 2. cluster by different parameter list
Rscript sourcePath/function_code/ori_seurat_cluster.R -i outputDataPath/runName/runName -o outputDataPath/runName/cluster/runName -s specias -w windowsize

### 3. compare cluster in step2 to get corresponding clusters
Rscript sourcePath/function_code/splitcell_mergecluster.R -i outputDataPath/runName/cluster -o outputDataPath/runName -r runName

### 4. get cells always in the same clusters
Rscript sourcePath/function_code/sc-clusterann.R -i outputDataPath/runName -o outputDataPath/runName -r runName -n runName.pca.clean_data.RData

### 5. get cells in different clusters
Rscript sourcePath/function_code/sc-clustersf.R -i outputDataPath/runName -o outputDataPath/runName -r runName -n runName.pca.clean_data.RData

### 6. annotation cluster by give markers
python3 sourcePath/function_code/ori_cluster_annotation.py -i outputDataPath/runName -o outputDataPath/runName -n runName -im user_marker.txt
```

Running cmCluster to get proper clustering results.

```
### 7. cmCluster
Rscript sourcePath/function_code/ori_cmCluster.R -i outputDataPath/runName -o outputDataPath/runName/evaluate -r runName
```

Visualization of cmCluster results.

```
### 8. visualization
Rscript sourcePath/function_code/get_triangle_matrix.R -i outputDataPath/runName/evaluate -o outputDataPath/runName/statistic -r runName
```

Here we recommend the shell commands with singularity in Linux system as this will increase the efficiency of analysis for big data.

# **Software requirements**
* python3 and module scanpy 1.4.4
* Seurat 2.3.4(with function Convert), monocle 2 and rhdf5 2.26.2 in R 3.5.1
* cellassign in R 3.6.1

# **Data requirements**
cmCluster requires:
* a raw counts matrix of single-cell RNA-Seq expression
* a cell marker list of certain cell types
The details of these required files will be described in data preparation

# **Demo figures**
![pipeline](https://github.com/huangyuwei301/cmCluster/blob/main/demo-picture.png)

# **Connect us**
Phone: 
+86-21-54920457

Email: 
bioinfo@picb.ac.cn

Please connect us through email.