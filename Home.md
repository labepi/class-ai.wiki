# Prolog Programming

Prolog é uma linguagem declarativa fundamentada na utilização de um formato específico de construção de cláusulas da lógica de predicados.
Essas cláusulas, denominadas cláusulas de Horn, e conceitos da lógica de predicados são explorados a seguir.

## Predicate Logic

Considere o seguinte argumento descrito em lógica de predicados.

$(\exists y)(\forall x)Lxy \qquad$            `premissa`  
$\therefore (\forall x)(\exists y)Lxy \qquad$ `conclusão`  

Assumindo, por exemplo, que o predicado relacional $Lab$ estabelece que $a$ gosta de $b$, temos que a premissa afirma que, no universo de discurso, existe $y$ para todo $x$ tal que $x$ gosta de $y$.
A partir dessa única premissa, o argumento conclui que para todo $x$ existe $y$ tal que $x$ gosta de $y$.
Em linguagem natural, o argumento define que se existe alguém de quem todo mundo gosta, então todo mundo gosta de alguém.

A seguir, é possível verificar que o argumento é válido pela seguinte prova por contradição.

` 1` $(\exists y)(\forall x)Lxy \qquad$                           `premissa`  
`  ` $\bullet \therefore (\forall x)(\exists y)Lxy \qquad$        `conclusão`  
` 2` $\bullet \text{ sup. } \neg(\forall x)(\exists y)Lxy \qquad$ `suposição`  
` 3` $\circ \therefore (\exists x)\neg(\exists y)Lxy \qquad$      `RQ em 2`  
` 4` $\circ \therefore \neg(\exists y)Lay \qquad$                 `DE em 3`  
` 5` $\circ \therefore (\forall y)\neg Lay \qquad$                `RQ em 4`  
` 6` $\circ \therefore (\forall x)Lxb \qquad$                     `DE em 1`  
` 7` $\circ \therefore Lab \qquad$                                `DU em 6`  
` 8` $\bullet \therefore \neg {L}ab \qquad$                       `DU em 5`  
` 9` $\therefore \neg\neg(\forall x)(\exists y)Lxy \qquad$        `RAA em 2, cont. 7 e 8`  
`10` $\therefore (\forall x)(\exists y)Lxy \qquad$                `SN em 9`

## Horn Clauses

Uma **fórmula atômica**, ou **átomo**, tem formato $P t_1 \dots t_n$ , onde $P$ representa um predicado e $t_i$ um termo.
Por exemplo, $Pj$ para representar "João é Professor" e $Arj$ para representar que "Romeu ama Julieta".

Um **literal** é um átomo ou a negação de um átomo, denominados, respectivamente, literal positivo e literal negativo.
Por exemplo, $Pj$ é um literal positivo, enquanto $\neg Pj$ é um literal negativo.

Uma **cláusula** é uma disjunção de literais no formato $(L_1 \vee L_2 \vee \dots \vee L_n)$ , onde cada $L_i$ é um literal.

Uma **cláusula de Horn** é uma cláusula com no máximo um literal positivo, podendo ser subclassificada em:
  * **cláusula definitiva**, uma cláusula de Horn com exatamente um literal positivo;
  * **cláusula unitária**, uma cláusula definitiva sem literais negativos; e
  * **cláusula objetivo**, uma cláusula de Horn sem literais positivos.

Cláusulas definitivas podem ser interpretadas como regras de inferência.
Por exemplo, considere a seguinte cláusula
$$(H \vee \neg G_1 \vee \dots \vee \neg G_n) \text{ ,}$$
que pode ser reescrita como 
$$(H \vee \neg (G_1 \wedge \dots \wedge G_n)) \text{ .}$$

Utilizando a seguinte equivalência semântica entre a disjunção e a implicação
$$(A \vee \neg B) \Leftrightarrow (B \rightarrow A) \text{ ,}$$
é possível reescrever a cláusula definitiva anterior como $((G_1 \wedge \dots \wedge G_n) \rightarrow H)$, ou
$$(H \leftarrow (G_1 \wedge \dots \wedge G_n)) \text{ .}$$

## The Language

Prolog usa as três cláusulas de Horn apresentadas como elementos de linguagem para construção de programas.
Utilizando o operador `:-` (dois pontos traço) para representar a operação de implicação $\leftarrow$, e `,` (vírgula) para a conjunção $\wedge$, tem-se os seguintes elementos de linguagem:
  * **regras**: cláusulas definitivas no formato `H :- G1, ..., Gn.`, onde `Gi` lê-se objetivo;
  * **fatos**: cláusulas unitárias no formato `H.`; e
  * **consultas**: cláusulas objetivo no formato `?- G1, ..., Gn.`.

Sobre a sintaxe da linguagem cabe reforçar que todos o elementos terminam com `.` (ponto) e que nas consultas o operador de implicação `:-` é substituído por `?-`.

Uma questão importante relacionada a utilização de cláusulas de Horn é que o processo de dedução ou prova de programas é significativamente simplificado por causa da sua sintaxe simples. Embora essa simplificação reduza o poder de expressão da lógica de predicados, é conhecido que com a utilização cláusulas de Horn é possível construir programas com a mesma representatividade computacional da máquina de Turing. Ou seja, a utilização de cláusulas de Horn permite escrever programas para tudo que é conhecido como computável.

Consider o seguinte programa.

```prolog
lover(r).
lover(p).
loved(j).
love(X,Y):-lover(X),loved(Y).
```

Ao realizar a consulta `?- love(X,Y).` tem-se o seguinte resultado.

```
?- love(X,Y).
X = r,
Y = j ;
X = p,
Y = j.
```

> **NOTA** - É possível experimentar programação em Prolog na plataforma on-line [SWISH](https://swish.swi-prolog.org/).

## Exemplos

1. Alice doesn’t love money.
1. Bob loves money.
1. Carol knew where the money was.
1. David works for Herman.
1. All who stole money love money.
1. All who stole money knew where the money was.
1. All who work for Herman hate Herman.
1. All who hate Herman stole money.

```prolog
does_not_love_money(alice).
loves_money(bob).
knew_where_was(carol).
works(david, herman).
loves_money(X) :- guilty(X).
knew_where_was(X) :- guilty(X).
hate(X, herman) :- works(X, herman).
guilty(X) :- hate(X, herman).
innocent(X) :- does_not_love_money(X).
```


# References

[1] Harry Gensler. [Introduction to Logic](https://www.routledge.com/Introduction-to-Logic/Gensler/p/book/9781138910591).  
[2] Peter Flach. [Simply Logical](https://book.simply-logical.space/src/simply-logical.html).  
[3] Markus Triska. [The Power of Prolog](https://www.metalevel.at/prolog).