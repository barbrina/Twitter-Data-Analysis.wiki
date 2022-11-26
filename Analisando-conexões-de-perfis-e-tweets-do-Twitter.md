# O método Louvain para detecção de comunidade em grandes redes

O método Louvain é um método simples, eficiente e fácil de implementar para identificar comunidades em grandes redes. O método tem sido usado com sucesso para redes de muitos tipos diferentes e para tamanhos de até 100 milhões de nós e bilhões de links. A análise de uma rede típica de 2 milhões de nós leva 2 minutos em um PC padrão. O método revela hierarquias de comunidades e permite ampliar as comunidades para descobrir sub-comunidades, sub-sub-comunidades, etc. É hoje um dos métodos mais utilizados para detectar comunidades em grandes redes.

## Um método de otimização ganancioso

O método é um método de otimização gananciosa que tenta otimizar a "modularidade" de uma partição da rede. A otimização é realizada em duas etapas. Primeiro, o método procura comunidades "pequenas" otimizando a modularidade localmente. Em segundo lugar, agrega nós pertencentes à mesma comunidade e constrói uma nova rede cujos nós são as comunidades. Essas etapas são repetidas iterativamente até que um máximo de modularidade seja alcançado e uma hierarquia de comunidades seja produzida. Embora a complexidade computacional exata do método não seja conhecida, o método parece ser executado no tempo O(n log n) com a maior parte do esforço computacional gasto na otimização no primeiro nível. A otimização de modularidade exata é conhecida por ser NP-difícil.

## Otimização de modularidade

A inspiração para este método de detecção de comunidade é a otimização da modularidade à medida que o algoritmo progride. A modularidade é um valor de escala entre −0,5 (agrupamento não modular) e 1 (agrupamento totalmente modular) que mede a densidade relativa das bordas dentro das comunidades em relação às bordas fora das comunidades. A otimização desse valor teoricamente resulta no melhor agrupamento possível dos nós de uma determinada rede. Mas como passar por todas as iterações possíveis dos nós em grupos é impraticável, algoritmos heurísticos são usados.

No método Louvain de detecção de comunidades, primeiro pequenas comunidades são encontradas otimizando a modularidade localmente em todos os nós, então cada pequena comunidade é agrupada em um nó e a primeira etapa é repetida. O método é semelhante ao método anterior de Clauset, Newman e Moore que conecta comunidades cuja fusão produz o maior aumento na modularidade.

# Grau de Centralidade

A concepção mais simples e intuitiva no que diz respeito à centralidade de um vértice é o número de contatos diretos que ele possui. Uma pessoa que se encontra em uma posição que permite o contato direto com muitos outros é vista pelos demais como  um canal maior de informações, razão pela qual dizemos ser mais central. Marvin Shaw, em 1964, usou o grau do vértice como medida de centralidade e, em seguida, outros estudiosos aplicaram variantes do grau em problemas de redes sociais. Nieminem, em 1974, foi quem chamou a  medida usada por Shaw e os demais pesquisadores de centralidade de grau, e ainda afirma ser esta a medida mais adequada (pelo menos até aquela data, 1979). Assim chamada, a centralidade de grau nada mais é que a contagem do número de adjacências de um vértice v<sub>k</sub>, ou seja, este parâmetro coincide com o próprio grau de v<sub>k</sub>. 
