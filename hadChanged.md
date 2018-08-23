O arquivo exporta um utilitário que retorna verdadeiro se objeto passado como argumento tiver atributos diferentes em relação à chamada anterior.

```javascript
const hadChanged = list => hand => Object.keys(list)
  .filter(k => hand[k] !== list[k])
  .reduce((a, b) => {
    list[b] = hand[b]
    return a || !!b
  }, false)
```
É utilizado pare evitar que as matrizes que não sofreram alteração sejam carregadas na memória de vídeo. Por exemplo, quando está editando um dos dedos, a matriz dos outros dedos e da direção do pulso não se modificam.
```javascript
// checkpads[0] valor inicial 
checkPads.push(hadChanged({chirlt: 0, eta: Infinity, gamma: Infinity}))
// (...)
if (checkAimSpin(hand)) {
  aimSpin.updater(hand)
  gl.uniformMatrix4fv(gl.uni.aimSpin, false, aimSpin.matrix)
}
```