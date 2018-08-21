A posição dos dedos e a distância entre as falanges são determinadas por dois arquivos, `shiftPad.js` e `padHeight.js` respectivamente. Ambos são um array de reais com 32bits que serão carregados na memória de vídeo para referenciar a disposição de cada instancia do sólido regular. 

![pads](img/pads.jpg "pads")

## shiftPad.js
São pares das posições x e y dos 5 dedos

```javasript
Float32Array([
  // thumb
  0.25, -Math.SQRT1_2,
  // index
  0.25, 0.0,
  // middle
  0.0, 0.0,
  // ring
  -0.25, 0.0,
  // pink
  -0.5, 0.0
])
```

## padHeight
As falanges possuem todas distância de 0.25, mas poderiam ser usados tamanhos proporcionais à anatomia real humana. São `3 * 5 = 15` falanges.

```javascript
const size = 1.0 / 4.0

const padHeight = new Float32Array([
  size,
  size,
  size,
  size,
  size,
  size,
  size,
  size,
  size,
  size,
  size,
  size,
  size,
  size,
  size
]
```