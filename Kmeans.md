## Main specifications of K-Means Algorithm [[1]](#1)
* partitioning method
* classification of the objects in one of k groups, where k chosen a priori
* cluster membership determined by calculating the centroid for each group
* assigning each object to the closest centroid

## Steps of K-Means Algorithm
1. Choosing k-number of clusters
2. Initializing the vectors of the K clusters (randomly selected)
3. For every new sample vector do: 
	3.1. Computing the distance between the new vector and every cluster’s vector (most common using the method of Euclidean distance)
	3.2. Assigning each object to the closest centroid
	3.3. Recomputing the closest vector with the new vector 

## Pros/Cons of K-Means Algorithm[[2]](#2)

| Pros | Cons |
| ------------- | ------------- |
| Easy to implement | Sensitive to initialization |
| Terminates at local optimum | Unable to handle noisy data or outliers  |
| No overlapping of the clusters | Needs specified number of clusters a priori |
| Efficient for large number of data | Difficult to compare with different numbers of clusters  |

## Time and space complexity of K-Means Algorithm [[1]](#1)
* Time complexity – _O(nkl)_, where _n_ – number of patterns, _k_ – number of clusters, _l_ – number of iterations
* Space complexity – _O(k+n)_ 
#### References
<a id="1">[1]</a>
Abu Abbas, O. (2008). International Arab Conference on Information Technology (ACIT). Comparisons Between Data Clustering Algorithms, Vol. 5, No. 3, 320–325. Retrieved August 16, 2022, from https://iajit.org/portal/PDF/vol.5,no.3/15-191.pdf. 

<a id="2">[2]</a>
Sundaram, V.M. (2012). HIGH DIMENSIONAL DATA ANALYSIS.
