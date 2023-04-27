# Introduction

![Robot Walk](https://raw.githubusercontent.com/jpzm/class-ai/main/share/robot-walk.svg)

1. **completeness**: a estratégia irá encontrar uma solução sempre que ela existir;
1. **optimality**: a solução encontrada é a melhor dentre todas as possíveis;
1. **space complexity**: a memória necessária para encontrar a solução; e
1. **time complexity**: o tempo necessário para encontrar a solução.

## Generic Search

`  `$\text{algorithm search}(A, v)$  
`1.`$\qquad m \leftarrow \text{memory}()$  
`2.`$\qquad m\cdot\text{insert}(v)$  
`3.`$\qquad \text{while not empty}(m) \text{ do}$  
`4.`$\qquad|\qquad w \leftarrow m\cdot\text{remove}()$  
`5.`$\qquad|\qquad \text{if not } (w\cdot\text{visited}) \text{ then}$  
`6.`$\qquad|\qquad|\qquad w\cdot\text{visited} \leftarrow \text{true}$  
`7.`$\qquad|\qquad|\qquad \text{for each } z \in A(w) \text{ do}$  
`8.`$\qquad|\qquad|\qquad|\qquad m\cdot\text{insert}(z)$  
`9.`$\qquad|\qquad|\qquad|\qquad z\cdot\text{origin} \leftarrow w$  

## Depth-first Search

O algoritmo de Busca em Profundidade (do inglês, Depth-First Search, ou DFS) é um algoritmo utilizado para percorrer ou buscar soluções em árvores ou grafos.

## Breadth-first Search

O algoritmo de Busca em Largura (do inglês, Breadth-First Search, ou BFS) é um algoritmo utilizado para percorrer ou buscar soluções em árvores ou grafos.