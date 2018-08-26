Glsl é uma linguagem similar ao C que possui tipos nativos para vetores e matrizes quadradas de até 4 dimensões, além de modificadores que determinam a localização e o acesso nos estágios do processamento gráfico. As variáveis com modificador `uniform` estão disponíveis para todas as threads, na geometria do projeto foi utilizada 210 `label`s (14 vértices x 15 `gl_InstanceID`).

## Fragment
```javascript
const FSHADER_SOURCE = `#version 300 es
precision lowp float;
out vec4 outColor;
in vec4 color;
void main() {
  outColor = color;
}`

export default FSHADER_SOURCE
```

## Vertex

```javascript
  if (vertex.z > 0.0) {
    if (currentFinger == 5 || fingerEditing && currentFinger == finger) {
      // red
      color = vec4(0.9, 0.2, 0.2, 1.0);
    } else if (currentFinger == finger) {
      // green
      color = vec4(0.2, 0.9, 0.2, 1.0);
    } else {
      // blue
      color = vec4(0.2, 0.2, 0.9, 1.0);
    }
  }else{
    // black
    color = vec4(0.2, 0.2, 0.2, 1.0);
  }
```