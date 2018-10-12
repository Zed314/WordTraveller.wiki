### VOC
```
[nb_docs]
[terme1],[offset1]
[terme2],[offset2] 
```
`terme` en `String` : mot indéxé.

`offset` en `int` : offset en nombre de mots.

`nb_docs` en `String` ou `int` : le nombre de documents déjà indéxé.

### PL
```
[DocId][Score(DocId,t)][tf(t)][DocId1][Score1(DocId1,t1)][tf(t1)][DocId2][Score2(DocId2,t2)][tf(t2)]...
```

`DocId` en `binaire` codé en 2 octets : Id du document.

`Score(DocId,t)` en `binaire` codé en 4 octets : Score calculé à partir de l'id du document et le terme associé.

`tf(t)` en binaire : Terme frequency, la frequence du terme dans le document.