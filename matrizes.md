As matrizes são geradas pelo processador na memória comum e depois são carregadas para a memória de vídeo. São 15 matrizes para as falanges e uma para o pulso.

```javascript
// funçao que atualiza a matriz
aimSpin.updater(hand)

// chamada do webgl que carrega a matriz na memória
gl.uniformMatrix4fv(gl.uni.aimSpin, false, aimSpin.matrix)
```

## Primeiro colunas
A linguagem glsl usa a notação matricial onde as colunas são indexadas primeiras, isto influencia na ordem dos elementos do vetor que carrega a matriz. Na prática deve-se linearizar a matriz transposta daquela que usualmente conhecemos.
```javascript
/*
** matriz
** a b c
** d e f
** g h i
*/
const matriz = [a, d, g, b, e, h, c, f, i]
```

UNITÁRIA

## aimSpin
asdf

## tilt