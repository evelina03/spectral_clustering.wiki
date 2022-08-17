# OPTICS CLUSTERING

## Introduction 
Ordering points to identify the cluster structure abbreviated as OPTICS is a density-based clustering and can be considered an extended version of DBSCAN. Instead of assigning cluster membership, OPTICS stores the order in which points/objects are processed. In addition to parameters Minimum point (MinPts) and threshold value (εps), OPTICS clustering requires core distance and a reachability distance for each object.[1]

## Definitions 

* **Minimum point (MinPts)**: MinPts is the minimum number of neighbors within “εps” radius.

* **Threshold value (εps)**: Eps defines the radius of the neighborhood around a point.

* **Core distance**: It is the minimum value of radius required to classify a given point as a core point. If the given point is not a Core point, then it’s Core Distance is undefined.

![Fig 1.1](https://user-images.githubusercontent.com/25837077/184937245-340a9672-c4d7-4e26-928e-088e518fa065.png)

* **Reachability distance**:Lets take a data point q. The Reachability distance between a point p and q is the maximum of the Core Distance of p and the Euclidean Distance between p and q. The Reachability Distance is not defined if q is not a Core point.

![Fig 1.2](https://user-images.githubusercontent.com/25837077/184937266-6ffa0dda-785e-4946-bc20-f5adc7a0febd.png)

## Steps for optics clustering using Python
**Step 1**: for each point in the database initialize the reachability distance

**Step 2**: Using epsilon and minPts, find all the neighbors of the selected point

**Step 3**:Check if the selected point is not noise. A point is noise if the core distance is undefined

**Step 4**: Initialize a priority queue to get the closest data point in terms of reachability distance

**Step 5**: Repeat the process for the next closest point

Check the link for the steps for optical clustering using Python -> [OPTICS.ipynb (https://git[hub.com/evelina03/spectral_clustering/blob/main/Dataset_1/OPTICS.ipynb)


## Pros/Cons of optics clustering

| PROS | CONS |
|----------------|-------------------|
|Discovers clusters with arbitrary shapes|Cost if more since it requires more memory space|
|Doesnt requires a predefined number of cluster in advance|Requires more computational power|
|Able to identify outliers(noise data)|It is also sensitive to parameters that define density|[3]


## Time complexity[2]
**Time Complexity** :O(n2)

## References
1. Ankerst, M., Breunig, M. M., Kriegel, H. P., & Sander, J. (1999). OPTICS: Ordering points to identify the clustering structure. ACM Sigmod record, 28(2), 49-60.
2. Juneja, T. (2021, August 6). OPTICS CLUSTERING. Retrieved August 16, 2022, from https://www.madrasresearch.org/post/optics-clustering. 
3. Roy - II, B. R. (2021, June 25). Retrieved August 16, 2022, from https://bobrupakroy.medium.com/optics-clustering-intro-76dcdaf94bde. 

