Grafo do universo do Forró modelado com Neo4j. Conecta estilos clássicos antigos, períodos de curtição, estilo romântico e artistas como Junior Vianna, Toca do Vale, Banda Frio Real e Forró de Qualidade ao nó central Gênero Forró.

CREATE (:Antigas)<-[:Possui_modelo]-({`2026/2010`: ""})<-[:Possui_periodo]-({`2026/2010`: ""})<-[:Interpretado por]-({`Frró real`: ""})<-[:_RELATED]-(`GENERÔ` {FORRO: ""})-[:_RELATED]->()-[:Interpretado por]->({`2026/2017`: ""})-[:Possui_periodo]->({`2026/2017`: ""})-[:Possui_modelo]->(:Antigas),
(:Antigas)<-[:Possui_modelo]-({`2026/2000`: ""})<-[:Possui_periodo]-({`2026/2000`: ""})<-[:Interprado por]-()<-[:_RELATED]-(`GENERÔ`)-[:_RELATED]->()-[:Interprado por]->({`2026/2012`: ""})-[:Possui_periodo]->({`2026/2012`: ""})-[:Possui_modelo]->(:Antigas),
(:CDs)<-[:_RELATED]-(`GENERÔ`)-[:_RELATED]->()-[:Interpretado por]->({`2026/2018`: ""})-[:Possui_periodo]->({`2026/2018`: ""})-[:Possui_modelo]->(:Antigas)
