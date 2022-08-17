## Main specifications of K-Means Algorithm [[1]](#1)
* partitioning method
* classification of the objects in one of k groups, where k chosen a priori
* cluster membership determined by calculating the centroid for each group
* assigning each object to the closest centroid

## Steps of K-Means Algorithm
1. Choosing k-number of clusters
2. Initializing the vectors of the K centroids (randomly selected)
3. For every new sample vector do:  
	3.1. Computing the distance between the new vector and every centroid’s vector (most common using the method of Euclidean distance)  
	3.2. Recomputing the closest vector with the new vector   
        3.3. Recomputing every centroid's vector (with the use of SSE _(Sum of Squared Errors)_)

At the end K-Means would look something similar to the image shown below. For this, dataset of patients with information about the patients and 
their symptoms is used. For visualising the clustering (with k=2) the method of PCA (Principal Component Analysis) is implied. PCA is preferred for this dataset, because it 'simplifies the complexity in high-dimensional data while retaining trends and patterns. It does this by transforming the data into fewer dimensions, which act as summaries of features' [[3]](#3).

![K-Means of Dataset, analysing Death Event from Heart Failure](https://user-images.githubusercontent.com/107316895/184944822-55cb9940-a6f8-494d-89a0-7f8317050b98.JPG)

Check the link for the steps for K-Means clustering using Python -> [KMEANS.ipynb](https://github.com/evelina03/spectral_clustering/blob/main/Dataset_1/KMEANS.ipynb)


## Pros/Cons of K-Means Algorithm[[2]](#2)

| Pros | Cons |
| ------------- | ------------- |
| Easy to implement | Sensitive to initialization |
| Terminates at local optimum | Unable to handle noisy data or outliers  |
| No overlapping of the clusters | Needs specified number of clusters a priori |
| Efficient for large number of data | Difficult to compare with different numbers of clusters  |

## Time and space complexity of K-Means Algorithm [[1]](#1)
* **Time complexity**: _O(nkl)_, where _n_ – number of patterns, _k_ – number of clusters, _l_ – number of iterations
* **Space complexity**: _O(k+n)_ 

#### References
<a id="1">[1]</a>
Abu Abbas, O. (2008). International Arab Conference on Information Technology (ACIT). Comparisons Between Data Clustering Algorithms, Vol. 5, No. 3, 320–325. Retrieved August 16, 2022, from https://iajit.org/portal/PDF/vol.5,no.3/15-191.pdf.  
<a id="2">[2]</a>
Sundaram, V.M. (2012). HIGH DIMENSIONAL DATA ANALYSIS.  
<a id="3">[3]</a>
Lever, J., Krzywinski, M. & Altman, N. Principal component analysis. Nat Methods 14, 641–642 (2017). https://doi.org/10.1038/nmeth.4346
