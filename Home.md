# Logic

Considere o seguinte argumento descrito em lógica de predicados.

$(\exists y)(\forall x)Lxy$  
$\therefore (\forall x)(\exists y)Lxy$  

A seguir, é possível verificar que o argumento é válido pela seguinte prova por contradição.

` 1` $(\exists y)(\forall x)Lxy$  
`  ` $\bullet \therefore (\forall x)(\exists y)Lxy$  
` 2` $\bullet \text{sup:} \neg(\forall x)(\exists y)Lxy$  
` 3` $\circ \therefore (\exists x)\neg(\exists y)Lxy \qquad$ `RQ em 2`  
` 4` $\circ \therefore \neg(\exists y)Lay \qquad$            `DE em 3`  
` 5` $\circ \therefore (\forall y)\neg Lay \qquad$           `RQ em 4`  
` 6` $\circ \therefore (\forall x)Lxb \qquad$                `DE em 1`  
` 7` $\circ \therefore Lab \qquad$                           `DU em 6`  
` 8` $\bullet \therefore \neg {L}ab \qquad$                  `DU em 5`  
` 9` $\therefore \neg\neg(\forall x)(\exists y)Lxy \qquad$   `RAA em 2, cont. 7 e 8`  
`10` $\therefore (\forall x)(\exists y)Lxy \qquad$           `SN em 9`