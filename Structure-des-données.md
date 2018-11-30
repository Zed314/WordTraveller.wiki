### VOC
```
[***NumberDifferentDocs***],[offset1]
[terme1],[offset2]
[terme2],[offset3] 
```
`terme` en `String` : mot indéxé.

`offset` en `int` : offset en nombre de mots, c'est-à-dire le nombre de mots à parcourir depuis le début du document jusqu'à arriver au début de la PL du mot suivant.

`***NumberDifferentDocs***` mot spécial virtuellement présent dans tous les documents, l'offset associé indique le nombre de documents indexés. La PL associée contient les IDs de tous les documents en question.

### PL
```
[DocId][Score(DocId,t)][ntd(t)][DocId1][Score1(DocId1,t1)][ntd(t1)][DocId2][Score2(DocId2,t2)][ntd(t2)]...
```

`DocId` en `binaire` codé en 2 octets : Id du document.

`Score(DocId,t)` en `binaire` codé en 4 octets : Score calculé à partir de l'id du document et le terme associé.

`ntd(t)` en binaire, sur 4 octets : Terme frequency, la frequence du terme dans le document.