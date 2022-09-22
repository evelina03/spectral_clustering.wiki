## Definition of Spectral Clustering Algorithm [[1]](#1)

* subcategory of Node Clustering Algorithms, which is a type of Graph Clustering
* goal of Node Clustering Algorithm is to minimize the weights of the edges across the partitions
* representing clusters with the use of eigenvalues and eigenvectors as a set of vertices (node)
* these nodes are derived from node-node (n x n) adjacency matrix of a graph

## Short summary of different types of Spectral Clustering Algorithms

## Comparison of the different types of Spectral Clustering Algorithms

| Algorithm | Short definition | Complexity | Parameters | Advantages | Disadvantages
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| EIGI Algorithm [[6]](#6)| linear ordering of the Fiedler eigenvector | O(n2) | ------------- | ------------- | ------------- |
| Melo Algorithm [[4]](#4)| ------------- | O(dn2) | ------------- | ------------- | ------------- |
| KP Algorithm [[6]](#6)| ------------- | O(n(bk2 + bklog(n))) | ------------- | ------------- | ------------- |
| Ukmeans Algorithm [[2]](#2)| uses the number of points as <br/>the initial number of clusters for<br/>solving the initialization problem. | O(ncd) | n - number of data points<br/>c - number of clusters<br/>d - dimension of data points | free of initializations and parameters<br/>automatically finding the number of clusters | ------------- |
| SM Algorithm [[3]](#3)| ------------- | O(dmn) | ------------- | ------------- | ------------- |
| KVV Algorithm [[3]](#3)| ------------- | O(dmn) | ------------- | ------------- | ------------- |
| NJW Algorithm [[4]](#4)| ------------- | O(dmn) | ------------- | ------------- | ------------- |
| MS Algorithm | ------------- | ------------- | ------------- | ------------- | ------------- |
| Anchor Algorithm [[5]](#5)| ------------- | O(dmn) | ------------- | ------------- | ------------- |
| Multiview Algorithm [[7]](#7)| ------------- | O(n3) | n - number of data samples | ------------- | ------------- |
| Self-tuning Algorithm | ------------- | ------------- | ------------- | ------------- | ------------- |

## Applications of Spectral Clustering Algorithms


#### References

<a id="1">[1]</a>
Aggarwal, C.C., Wang, H. (2010). A Survey of Clustering Algorithms for Graph Data. In: Aggarwal, C., Wang, H. (eds) Managing and Mining Graph Data. Advances in Database Systems, vol 40. Springer, Boston, MA. https://doi.org/10.1007/978-1-4419-6045-0_9  

<a id="2">[2]</a>
K. P. Sinaga and M. -S. Yang, "Unsupervised K-Means Clustering Algorithm," in IEEE Access, vol. 8, pp. 80716-80727, 2020, https://doi.org/10.1109/ACCESS.2020.2988796

<a id="3">[3]</a>
http://www.ijecbs.com/January2011/N6Jan2011.pdf

<a id="4">[4]</a>
http://i2pc.es/coss/Docencia/SignalProcessingReviews/Nascimento2011.pdf

<a id="5">[5]</a>
https://arxiv.org/pdf/2006.13984.pdf 

<a id="6">[6]</a>
http://i2pc.es/coss/Docencia/SignalProcessingReviews/Nascimento2011.pdf

<a id="7">[7]</a>
https://arxiv.org/pdf/2010.07573.pdf