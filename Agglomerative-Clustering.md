## Definition of Agglomerative Clustering Algorithm [[1]](#1)
Agglomerative Clustering is part of the group of hierarchical clustering. In contrast to K-Means Algorithm, which is partitioning algorithm:  
* hierarchical clustering algorithms combine or divide existing groups  
* this result in creating a hierarchical structure  
* different types of clustering use different type of distance between the members of two clusters  
	* complete linkage (maximum distance), average linkage (average distance) and single linkage (minimum distance)  

## Steps of Agglomerative Clustering Algorithm [[1]](#1)
Regardless of the variant of agglomerative clustering algorithm, the steps that are followed are the same.  
1. Computing the proximity matrix containing the distance between each member, which leads to forming patterns, which are treated as clusters
2. Using the proximity matrix find the most similar pair of clusters and merge them into one cluster. Update the proximity matrix. 
3. If all patterns are in one cluster – this is the end of the algorithm. Otherwise, repeat step 2. 

In some cases an optimum number of clusters is needed in advance. This is achieved by creating a dendrogram. Example for such is shown on the image below, where complete linkage has been used. Here two clusters can be defined as optimal.

![Dendogram](https://user-images.githubusercontent.com/107316895/184952199-340487e4-4026-40cd-9105-02309d1e9443.JPG)

After specifying the number of clusters and the type of linkage, the hierarchical clustering would look similar to what is shown below. For this, dataset of patients with information about the patients and their symptoms is used. For visualising the clustering (with k=2) the method of PCA (Principal Component Analysis) is implied. PCA is preferred for this dataset, because it 'simplifies the complexity in high-dimensional data while retaining trends and patterns. It does this by transforming the data into fewer dimensions, which act as summaries of features' [[2]](#2).

![VisHAC](https://user-images.githubusercontent.com/107316895/184953166-c3e6d1ef-50ae-4314-b177-f73204f15e5b.JPG)

Check the link for the steps for agglomerative clustering using Python -> [AGGLO.ipynb](https://github.com/evelina03/spectral_clustering/blob/main/Dataset_1/AGGLO.ipynb)

## Pros/Cons of Agglomerative Clustering Algorithm

| PROS | CONS |
|----------------|-------------------|
|Dendrograms help us in clear visualization|Computationally demanding, fails on larger sets|
|Easy to implement|Very sensitive to ourliers|
|No need for information about how many numbers of clusters are required|It is not possible to undo the previous step|

## Time and space complexity of Agglomerative Clustering Algorithm [3]
**Time complexity**: O(N3)  
**Space complexity**: O(N2) 

#### References
<a id="1">[1]</a>
Abu Abbas, O. (2008). International Arab Conference on Information Technology (ACIT). Comparisons Between Data Clustering Algorithms, Vol. 5, No. 3, 320–325. Retrieved August 16, 2022, from https://iajit.org/portal/PDF/vol.5,no.3/15-191.pdf.  
<a id="2">[2]</a>
Lever, J., Krzywinski, M. & Altman, N. Principal component analysis. Nat Methods 14, 641–642 (2017). https://doi.org/10.1038/nmeth.4346  
<a id="3">[3]</a>
Debomit Dey.(2021, October 6). ML | Hierarchical clustering (Agglomerative and Divisive clustering). Retrieved August 16, 2022 from https://www.geeksforgeeks.org/ml-hierarchical-clustering-agglomerative-and-divisive-clustering/
 
