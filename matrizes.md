As matrizes são geradas pelo processador na memória comum e depois são carregadas para a memória de vídeo. São 15 matrizes para as falanges e uma para o pulso.

```javascript
// funçao que atualiza a matriz
aimSpin.updater(hand)

// chamada do webgl que carrega a matriz na memória
gl.uniformMatrix4fv(gl.uni.aimSpin, false, aimSpin.matrix)
```
UNITÁRIA
COLUNA MAIOR

## aimSpin
asdf

## tilt