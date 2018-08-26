As matrizes são geradas pelo processador na memória comum e depois são carregadas para a memória de vídeo. São 15 matrizes para as falanges e uma para o pulso. Cada módulo exporta um objeto que contem a função que atualiza a matriz para os novos ângulos fornecidos como parâmetro e a matriz gerada.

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

## tilt
As falanges medianas e externas possuem apenas um eixo de movimento, `alfa` ou `beta`. As falanges da base possuem movimento no mesmo eixo, `gamma`, e também lateral, `eta`. Além disto o polegar possui uma inclinação e uma rotação extra, que tem valores espelhados para cada mão.

```javascript
const matrixes = []
for (let i = 0; i < 15; i++) {
  matrixes.push(new Float32Array([
    1.0, 0.0, 0.0,
    0.0, 1.0, 0.0,
    0.0, 0.0, 1.0
  ]))
}

const mkThumbEtaGammaUpdater = idx => ({chirlt, eta, gamma}) => {
  const ce = Math.cos(eta)
  const se = Math.sin(eta)
  const cg = Math.cos(gamma)
  const sg = Math.sin(gamma)

  // Eta * Gamma
  const a = []
  a[0] = ce
  a[1] = se
  a[2] = 0
  a[3] = -se * cg
  a[4] = ce * cg
  a[5] = sg
  a[6] = se * sg
  a[7] = -ce * sg
  a[8] = cg

  const chiPI4 = chirlt * Math.PI / 4
  const cPI4 = Math.cos(chiPI4)
  const sPI4 = Math.sin(chiPI4)
  // rotY * E * G
  const b = []
  b[0] = cPI4 * a[0] + sPI4 * a[2]
  b[1] = a[1]
  b[2] = -sPI4 * a[0] + cPI4 * a[2]
  b[3] = cPI4 * a[3] + sPI4 * a[5]
  b[4] = a[4]
  b[5] = -sPI4 * a[3] + cPI4 * a[5]
  b[6] = cPI4 * a[6] + sPI4 * a[8]
  b[7] = a[7]
  b[8] = -sPI4 * a[6] + cPI4 * a[8]

  // rotZ * rotY * E * G
  matrixes[idx][0] = cPI4 * b[0] - sPI4 * b[1]
  matrixes[idx][1] = sPI4 * b[0] + cPI4 * b[1]
  matrixes[idx][2] = b[2]
  matrixes[idx][3] = cPI4 * b[3] - sPI4 * b[4]
  matrixes[idx][4] = sPI4 * b[3] + cPI4 * b[4]
  matrixes[idx][5] = b[5]
  matrixes[idx][6] = cPI4 * b[6] - sPI4 * b[7]
  matrixes[idx][7] = sPI4 * b[6] + cPI4 * b[7]
  matrixes[idx][8] = b[8]
}

const mkBetaUpdater = idx => ({beta}) => {
  const cb = Math.cos(beta)
  const sb = Math.sin(beta)
  matrixes[idx][4] = cb
  matrixes[idx][5] = sb
  matrixes[idx][7] = -sb
  matrixes[idx][8] = cb
}

const mkAlphaUpdater = idx => ({alpha}) => {
  const ca = Math.cos(alpha)
  const sa = Math.sin(alpha)
  matrixes[idx][4] = ca
  matrixes[idx][5] = sa
  matrixes[idx][7] = -sa
  matrixes[idx][8] = ca
}

const updateres = []
updateres.push(mkThumbEtaGammaUpdater(0))
updateres.push(mkBetaUpdater(1))
updateres.push(mkAlphaUpdater(2))

```

## aimSpin
O movimento do pulso carrega consigo toda a mão, consequentemente todos os dedos. Esta matriz é aplicada para todos os vértices de todos os sólidos que representam as falanges. São dois movimentos compostos, um de giro do pulso, feito por uma matriz de rotação no eixo z, definido pela variável `spin`. Depois se aplica uma matriz de rotação sob um eixo arbitrário, que é construído com as variáveis `theta` e `phi.


```javascript
const updater = function updater ({theta, phi, spin}) {
  rotZ(spin)                 // Cria matrixRotZ
  thetaPhi2AU({theta, phi})  // Determina ângulo A e eixo U
  rotAU()                    // Cria matrixRotAU

  /* multiplicação esquemática
  **
  ** matrix = matrixRotAU * matrixRotZ
  **
  */

}

export {matrix, updater}

```
