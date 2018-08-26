Glsl é uma linguagem similar ao C que possui tipos nativos para vetores e matrizes quadradas de até 4 dimensões, além de modificadores que determinam a localização e o acesso nos estágios do processamento gráfico. As variáveis com modificador `uniform` estão disponíveis para todas as threads, na geometria do projeto foi utilizada 210 `label`s (14 vértices x 15 `gl_InstanceID`).

## Fragment
Responsável por colorir os pixel, este shader aqui possui muito pouco trabalho. Ele recebe a variável `color` do estágio anterior, que é uma interpolação da mesma variável retornado pelo shader de vértice, e aplica este mesmo valor na variável de saída.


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
const VSHADER_SOURCE = `#version 300 es
uniform int currentFinger;
uniform bool fingerEditing;
out vec4 color;

/(...)

void main() {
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
}`

export default VSHADER_SOURCE
```