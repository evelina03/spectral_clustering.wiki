## Definition of Agglomerative Clustering Algorithm [[1]](#1)
Agglomerative Clustering is part of the group of hierarchical clustering. In contrast to K-Means Algorithm, which is partitioning algorithm:  
*  hierarchical clustering algorithms combine or divide existing groups  
* this result in creating a hierarchical structure  
* different types of clustering use different type of distance between the members of two clusters  
	* complete linkage (maximum distance), average linkage (average distance) and single linkage (minimum distance)  
## Steps of Agglomerative Clustering Algorithm [[1]](#1)
Regardless of the variant of agglomerative clustering algorithm, the steps that are followed are the same.  
1. Computing the proximity matrix containing the distance between each member, which leads to forming patterns, which are treated as clusters
2. Using the proximity matrix find the most similar pair of clusters and merge them into one cluster. Update the proximity matrix. 
3. If all patterns are in one cluster – this is the end of the algorithm. Otherwise repeat step 2. 

## Pros/Cons of Agglomerative Clustering Algorithm

| PROS | CONS |
|----------------|-------------------|
|Dendrograms help us in clear visualization|computationally demanding, fails on larger sets|
|Easy to implement|Very sensitive to ourliers|
| No need for information about how many numbers of clusters are required|It is not possible to undo the previous step|

## Time and space complexity of Agglomerative Clustering Algorithm
**Time complexity**: O(N3) 
**Space complexity**: O(N2) 

#### References
<a id="1">[1]</a>
Abu Abbas, O. (2008). International Arab Conference on Information Technology (ACIT). Comparisons Between Data Clustering Algorithms, Vol. 5, No. 3, 320–325. Retrieved August 16, 2022, from https://iajit.org/portal/PDF/vol.5,no.3/15-191.pdf.


<a id="3">[3]</a>
Debomit Dey.(https://auth.geeksforgeeks.org/user/Debomit%20Dey/articles)(2021, October 6). ML | Hierarchical clustering (Agglomerative and Divisive clustering). Retrieved August 16, 2022 from https://www.geeksforgeeks.org/ml-hierarchical-clustering-agglomerative-and-divisive-clustering/
 
