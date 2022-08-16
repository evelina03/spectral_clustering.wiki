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
**Step 1**: Import the required libraries

<img width="400" alt="Screenshot 2022-08-16 200226" src="https://user-images.githubusercontent.com/25837077/184951658-2294b0c1-16db-40ec-9368-027d2264b46d.png">


**Step 2**: Load the data
One can load data using csv file

<img width="400" alt="Screenshot 2022-08-16 200840" src="https://user-images.githubusercontent.com/25837077/184949461-1587c52a-704a-412f-8c89-25b13f4147bf.png">

**Step 3**: Build the clustering model
Optics() method from sklearn is used.
<img width="400" alt="Screenshot 2022-08-16 200918" src="https://user-images.githubusercontent.com/25837077/184949623-6c0cb977-e6cf-492a-b6b3-e812d4aac75e.png">

**Step 4**: Visualize the results.
We have simplified the visualization using PCA (Principal Component Analysis) since it simplifies the complexity of data with higher dimensions.

<img width="400" alt="Screenshot 2022-08-16 201005" src="https://user-images.githubusercontent.com/25837077/184949666-105d630d-267f-4eb0-af65-6b0d1ee63df7.png">


## Pros/Cons of optics clustering

| PROS | CONS |
|----------------|-------------------|
|Discovers clusters with arbitrary shapes|Cost if more since it requires more memory space|
|Doesnt requires a predefined number of cluster in advance|Requires more computational power|
|Able to identify outliers(noise data)|It is also sensitive to parameters that define density|[3]


## Time complexity[2]
**Time Complexity** : O ( n 2 )

## References
1. Ankerst, M., Breunig, M. M., Kriegel, H. P., & Sander, J. (1999). OPTICS: Ordering points to identify the clustering structure. ACM Sigmod record, 28(2), 49-60.
2. Juneja, T. (2021, August 6). OPTICS CLUSTERINGTanya Juneja. Retrieved August 16, 2022, from https://www.madrasresearch.org/post/optics-clustering. 
3. Roy - II, B. R. (2021, June 25). Retrieved August 16, 2022, from https://bobrupakroy.medium.com/optics-clustering-intro-76dcdaf94bde. 

