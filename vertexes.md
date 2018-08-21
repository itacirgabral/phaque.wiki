Cada instância do sólido regular é construída através de dois aquivos. O `vertexCoordinates.js` é carregado uma vez na memória de vídeo e possui as coordenadas originais que serão utilizadas. O arquivo `vertexSequence.js` são índices da ordem que essas coordenadas devem ser lidas e é consumido pelo processo de vídeo a cada frame para a construção do modelo 3D.

```javascript
// vertexCoordinates.js
const scl = 10.0 // scale factor

const vertexCoordinates = new Float32Array([
  0.375 / scl, 0.75 / scl, 0.375 / scl, 1,
  0.375 / scl, -0.75 / scl, 0.375 / scl, 1,
  -0.375 / scl, -0.75 / scl, 0.375 / scl, 1,
  -0.375 / scl, 0.75 / scl, 0.375 / scl, 1,
  0.5 / scl, 1.0 / scl, -0.5 / scl, 1,
  0.5 / scl, -1.0 / scl, -0.5 / scl, 1,
  -0.5 / scl, -1.0 / scl, -0.5 / scl, 1,
  -0.5 / scl, 1.0 / scl, -0.5 / scl, 1
])
```
```javascript
//vertexSequence.js
const vertexData = new Float32Array([
  0,
  1,
  3,
  2,
  6,
  1,
  5,
  0,
  4,
  3,
  7,
  6,
  4,
  5
])
```