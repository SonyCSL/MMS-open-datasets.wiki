# MMS （Metadiversity Management System） Open Datasets

## Contents

### A global biotic interaction data with two types of centralities.
This page is prepared in order to provide public access to the dataset used in the referenced paper(Funabashi, et al.[1]).

This dataset, as a whole, is founded on [GloBI](https://github.com/globalbioticinteractions/globalbioticinteractions/wiki) GLobal Biotic Interaction[2] dataset but enriched with calculated centrality indices such as `betweenness centrality` and `PageRank`.

The dataset here is based on the downloaded data of `stable` from `interactions.tsv.gz` on 14/6/2023 from GloBI's link below.
https://www.globalbioticinteractions.org/data  

Using the above `interactions.tsv` file the centralities were calculated as follows<br>
1. Capitalize `Source/TargetTaxonName`, and set it as `Node`. (dealt with undirected and unweighted graph)
2. For records that have `"No name"` or `"Null"` in `TaxonName`, as its calculated centralities are largely unstable, input zeros instead.  
3. `betweenness centrality` is calculated based on the approximate algorythm[3]. The codes are also publicly available[4]  
4. `PageRank` is calculated with Python library `NetworkX` [PageRank](https://networkx.org/documentation/networkx-2.6.2/reference/algorithms/generated/networkx.algorithms.link_analysis.pagerank_alg.pagerank.html#networkx.algorithms.link_analysis.pagerank_alg.pagerank) algorithms.

The compiler and module version used in the calculation is as follows: 
```  
g++: MinGW.org GCC Build-2 9.2.0
Python: 3.8.10
NetworkX: v2.6.3
```

<br>
<br>
<br>
<br>

***


## Download

https://github-globi.s3.ap-northeast-1.amazonaws.com/interaction_with_centrality.tsv

## License
This dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).


<br>
<br>
<br>
<br>


## Support and Community
For further support please do not hesitate to contact us via email below.

syneco-comm@csl.sony.co.jp
<br>
<br>
<br>
<br>
## Reference

### GloBI(Portal)  
https://www.globalbioticinteractions.org/  
<img src="https://github.com/SonyCSL/MMS-open-datasets/assets/119495815/86352675-832b-412a-86f5-8d25be92fb3f" width="256">

### Paper references
[1]M. Funabashi, T. Minami, Dynamical assessment of aboveground and underground biodiversity with supportive AI
Measurement: Sensors, 18 (2021), Article 100167.
https://www.sciencedirect.com/science/article/pii/S2665917421001306

[2]Jorrit H. Poelen, James D. Simons and Chris J. Mungall. (2014). Global Biotic Interactions: An open infrastructure to share and analyze species-interaction datasets. Ecological Informatics. https://doi.org/10.1016/j.ecoinf.2014.08.005.
https://www.sciencedirect.com/science/article/pii/S1574954114001125

[3] Y. Yoshida, Almost linear-time algorithms for adaptive betweenness centrality using hypergraph sketches. In Proceedings of the 20th ACM SIGKDD international conference on Knowledge discovery and data mining (KDD'14). ACM, New York, NY, USA, 1416-1425, 2014.  
DOI=http://dx.doi.org/10.1145/2623330.2623626

[4] https://github.com/yyoshida/KDD2014
