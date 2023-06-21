# MMS （Metadiversity Management System） Open Datasets

## Contents

### A global biotic interaction data with two types of centralities.
This page is prepared in order to provide public access to the dataset used in the referenced paper(Funabashi, et al.[1]).

This dataset, as a whole, is founded on [GloBI](https://github.com/globalbioticinteractions/globalbioticinteractions/wiki) GLobal Biotic Interaction[2] dataset but enriched with calculated centrality indices such as `betweenness centrality` and `PageRank`.

今回用いたデータは2023/6/14に以下`interactions.tsv.gz`の`stable`より取得したデータをベースとして用いた.  
https://www.globalbioticinteractions.org/data

上記`interactions.tsv`ファイルを用いて，中心性は以下のように算出した。<br>
`Source/TargetTaxonName`をCapitalizeし，`Node`として設定, 無向/重み無しグラフとして扱う.  
`TaxonName`が`No name` or `Null`なレコードについては中心性解析結果が非常に大きく出てしまうので，今回は結果を0とした.  
`betweenness centrality`はこちらの論文[3]の近似アルゴリズムを用いて計算した. コードもこちらで公開されている.[4]  
`PageRank`はPythonのライブラリ`NetworkX`の[PageRank](https://networkx.org/documentation/networkx-2.6.2/reference/algorithms/generated/networkx.algorithms.link_analysis.pagerank_alg.pagerank.html#networkx.algorithms.link_analysis.pagerank_alg.pagerank)アルゴリズムを用いて計算した。  
計算に用いたコンパイラ、モジュールのバージョンは以下の通り. 
```  
g++ : MinGW.org GCC Build-2 9.2.0
Python : 3.8.10
NetworkX : v2.6.3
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
For any further support please do not hesitate to contact us via below email.

syneco-comm@csl.sony.co.jp
<br>
<br>
<br>
<br>
## Reference

### GloBI(Portal)
https://www.globalbioticinteractions.org/

### Paper references
[1]M. Funabashi, T. Minami, Dynamical assessment of aboveground and underground biodiversity with supportive AI
Measurement: Sensors, 18 (2021), Article 100167.
https://www.sciencedirect.com/science/article/pii/S2665917421001306

[2]Jorrit H. Poelen, James D. Simons and Chris J. Mungall. (2014). Global Biotic Interactions: An open infrastructure to share and analyze species-interaction datasets. Ecological Informatics. https://doi.org/10.1016/j.ecoinf.2014.08.005.
https://www.sciencedirect.com/science/article/pii/S1574954114001125

[3] Y. Yoshida, Almost linear-time algorithms for adaptive betweenness centrality using hypergraph sketches. In Proceedings of the 20th ACM SIGKDD international conference on Knowledge discovery and data mining (KDD'14). ACM, New York, NY, USA, 1416-1425, 2014.  
DOI=http://dx.doi.org/10.1145/2623330.2623626

[4] https://github.com/yyoshida/KDD2014
