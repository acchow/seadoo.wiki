**<h1>hashemi</h1>**

Installation requirements and usage instructions: 
[README.md](https://github.com/acchow/seadoo#readme)
<br></br><br></br>

<h2>search.py</h2>
This is an initial implementation of the Hashemi procedure, which leverages 
mathematical theories (ontologies) that are used to decipher complex data 
relationships. Through ontology reasoning, background information can be deduced
from user-provided models (examples and counterexamples) to answer natural 
language questions (e.g., in financial applications) that cannot be answered by 
simple retrieval via a query language (i.e., SQL). 

<br></br>
The script searches through an existing hierarchy of theories represented as a 
chain decomposition, and returns brackets from each chain, which enclose all 
matching theories. The search is done by checking consistency for all examples and 
inconsistency for all counterexamples using the Natural Language Toolkit API to 
access Prover9/Mace4. 

<h3>Next steps</h3>
<ul>
    <li>
    removing requirement of user to provide translation definitions
    </li>
    <li>
    further testing on 
    <a href="https://github.com/gruninger/colore/tree/master/verification/core/bipartite_incidence/axioms">
    bipartite incidence structure ontologies
    </a>
    </li>
    <li>
    expanding the search to multiple hierarchies
    </li>
</ul>
