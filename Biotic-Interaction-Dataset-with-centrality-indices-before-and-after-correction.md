# Contents

## A global biotic interaction data with two types of centralities and with before and after correction indices.

(This page is prepared to provide public access to the dataset used in the referenced paper(Funabashi, et al.[1]).)

This dataset is based on an open data provided by [GLobal Biotic Interaction](https://www.globalbioticinteractions.org/about)(GloBI) [2].  
We added three types of centrality indices: `degree centrality`, `betweenness centrality` and `PageRank`.

The basic data is `interactions.tsv.gz　(stable　version)`[3] downloaded on 14/6/2023 from the link below.
https://www.globalbioticinteractions.org/data

Using `interactions.tsv` above the centralities were calculated as follows.  
1. Capitalize `Source/TargetTaxonName`, and set it as `nodes`.
2. We treat the dataset as an unweighted, undirected graph.
3. If TaxonName is either "No name" or "Null", assign zero instead.
4. `degree centrality` is calculated using the Python library NetworkX [Degree Centrality](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.degree_centrality.html) algorithms. 
5. `betweenness centrality` is also calculated using the Python library NetworkX [Betweenness Centrality](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.betweenness_centrality.html) algorithms[6].
6. `PageRank` is also calculated with Python library `NetworkX` [PageRank](https://networkx.org/documentation/networkx-2.6.2/reference/algorithms/generated/networkx.algorithms.link_analysis.pagerank_alg.pagerank.html#networkx.algorithms.link_analysis.pagerank_alg.pagerank) algorithms.

In this study, we followed the method described in the Funabashi et al.[] to calculate the corrected values for each centrality measure. For nodes in the GloBI dataset with a TaxonRank of "Species," we calculated the theoretical centrality values through power-law fitting based on the Maximum Likelihood Estimation (MLE) and Kolmogorov-Smirnov (KS) test, and stored these values as a new column labeled "after correction" in the dataset. For details on the methodology, please refer to the paper.

The versions of compiler and module used in the calculation are as follows: 
```  
g++: MinGW.org GCC Build-2 9.2.0
Python: 3.8.10
NetworkX: v2.6.3
```

***


## Download

https://github-globi.s3.ap-northeast-1.amazonaws.com/interaction_with_centrality.tsv.xz

## License
This dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Support and Community
For further support, please contact us via the email below.

syneco-comm@csl.sony.co.jp

## Reference

### GloBI(Portal)  
https://www.globalbioticinteractions.org/  
![globi_long](https://github.com/SonyCSL/MMS-open-datasets/assets/119495815/af93d02b-4a34-4458-85be-d07fc9f5be43)


### Paper references
[1]M. Funabashi, T. Minami, Dynamical assessment of aboveground and underground biodiversity with supportive AI
Measurement: Sensors, 18 (2021), Article 100167.
https://www.sciencedirect.com/science/article/pii/S2665917421001306

[2]Jorrit H. Poelen, James D. Simons and Chris J. Mungall. (2014). Global Biotic Interactions: An open infrastructure to share and analyze species-interaction datasets. Ecological Informatics. https://doi.org/10.1016/j.ecoinf.2014.08.005.
https://www.sciencedirect.com/science/article/pii/S1574954114001125

[3] GloBI Community. (2022). Global Biotic Interactions: Interpreted Data Products (0.5) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7348355

[4] Y. Yoshida, Almost linear-time algorithms for adaptive betweenness centrality using hypergraph sketches. In Proceedings of the 20th ACM SIGKDD international conference on Knowledge discovery and data mining (KDD'14). ACM, New York, NY, USA, 1416-1425, 2014.  
DOI=http://dx.doi.org/10.1145/2623330.2623626

[5] https://github.com/yyoshida/KDD2014

[6] A.A.Hagberg,D.A.SchultandP.J.Swart,“Exploringnetworkstructure, dynamics, and function using NetworkX,” In Proceedings of the 7th Python in Science Conference (SciPy2008), Gäel Varoquaux, Travis Vaught, and Jarrod Millman (Eds), (Pasadena, CA USA), pp. 11–15, Aug (2008)