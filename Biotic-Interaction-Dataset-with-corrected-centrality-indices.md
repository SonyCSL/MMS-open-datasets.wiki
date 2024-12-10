# Contents

## Global biotic interaction data with three types of centrality indices and correction of potential reporting biases

This page is prepared to provide public access to the dataset used in the ref.[1].

This dataset is based on the open data provided by [GLobal Biotic Interaction](https://www.globalbioticinteractions.org/about)(GloBI) [2].  

* We added three types of centrality indices: `degree centrality`(DC), `betweenness centrality`(BC), and `PageRank`(PR).

   The basic data is `interactions.tsv.gz`(stable　version)[3] downloaded on 14/6/2023 from the link below.
   https://www.globalbioticinteractions.org/data

   Using `interactions.tsv`, the centrality indices were calculated as follows.  
 1. Capitalize `Source/TargetTaxonName`, and set it as `nodes`.
 2. We treat the dataset as an unweighted, undirected graph.
 3. If TaxonName is either "No name" or "Null", assign zero instead.
 4. `degree centrality` is calculated with the Python library NetworkX [Degree Centrality](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.degree_centrality.html) algorithm. 
 5. `betweenness centrality` is calculated with the Python library NetworkX [Betweenness Centrality](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.betweenness_centrality.html) algorithm[4].
 6. `PageRank` is calculated with the Python library `NetworkX` [PageRank](https://networkx.org/documentation/networkx-2.6.2/reference/algorithms/generated/networkx.algorithms.link_analysis.pagerank_alg.pagerank.html#networkx.algorithms.link_analysis.pagerank_alg.pagerank) algorithm.

* For the calculation of corrected values of the centralities, we used the method described in ref.[1]. For the nodes in the GloBI dataset with a TaxonRank of "Species," we calculated the theoretical centrality values through the power-law fitting based on the Maximum Likelihood Estimation (MLE) and the Kolmogorov-Smirnov (KS) statistic. The corrected centrality values are stored as the new columns labeled "after correction" in the dataset.

   The versions of the compiler and Python library are as follows: 
```  
   Python: 3.10
   NetworkX: 3.3
   nx-cugraph-cu12: 24.6.1
```

***


## Download
https://github-globi.s3.ap-northeast-1.amazonaws.com/interaction_with_centrality_corrected.tsv.xz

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
[1] Masatoshi Funabashi, Kei Aria Nonaka and Tomoyuki Minami “Scale-Free Correction of Under-/Over-Reported Biases in Global Biotic Interaction Network” IEEE Proceedings of the 2024 World Conference on Complex Systems (WCCS), November 11-14, 2024, Mohammedia, Morocco

[2]Jorrit H. Poelen, James D. Simons and Chris J. Mungall. (2014). Global Biotic Interactions: An open infrastructure to share and analyze species-interaction datasets. Ecological Informatics. https://doi.org/10.1016/j.ecoinf.2014.08.005.
https://www.sciencedirect.com/science/article/pii/S1574954114001125

[3] GloBI Community. (2022). Global Biotic Interactions: Interpreted Data Products (0.5) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7348355

[4] A.A.Hagberg,D.A.SchultandP.J.Swart,“Exploringnetworkstructure, dynamics, and function using NetworkX,” In Proceedings of the 7th Python in Science Conference (SciPy2008), Gäel Varoquaux, Travis Vaught, and Jarrod Millman (Eds), (Pasadena, CA USA), pp. 11–15, Aug (2008)