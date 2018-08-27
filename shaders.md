Glsl é uma linguagem similar ao C que possui tipos nativos para vetores e matrizes quadradas de até 4 dimensões, além de modificadores que determinam a localização e o acesso nos estágios do processamento gráfico. As variáveis com modificador `uniform` estão disponíveis para todas as threads, as variáveis com modificados `in` ou `out` encaminham dados através dos estágios de execução.

## Fragment
Responsável por colorir os pixel, aqui este shader possui muito pouco trabalho. Ele recebe a variável `color` do estágio anterior, que é uma interpolação da variável retornado pelo shader de vértice, e aplica este mesmo valor na variável de saída.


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
O shader de vértice é responsável por calcular a geometria dos triângulos operando transformações em seus vértices, no trecho abaixo está parte do código responsável por selecionar a cor e a passar para os próximos estágios.

```javascript
const VSHADER_SOURCE = `#version 300 es

uniform int currentFinger;
uniform bool fingerEditing;

out vec4 color;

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

## Movimentos compostos
A movimentação da base dos dedos levam junto todas as falanges subsequentes. A maneira tradicional de se fazer isto é criar uma matriz composta que traduz todos os movimentos, assim se a falange da base mudar de posição as matrizes das falanges subsequentes também se alteram e deve ser atualizadas. Aqui optou-se por cada matriz se restringir aos movimentos da sua falange e produzir a composição de movimentos no shader.

```javascript
const VSHADER_SOURCE = `#version 300 es

in vec3 label;
uniform vec3 vertexCoordinates[8];

uniform float padHeight[15];
uniform vec2 shiftPad[5];

uniform float chirlt;
uniform mat3 aimSpin;
uniform mat3 tilt[15];

void main() {
  vec3 vertex = vertexCoordinates[int(label)];
  
  int finger = gl_InstanceID / 3;
  int pad = gl_InstanceID - 3 * finger;

  switch (pad) {
    case 2:
      vertex.y = vertex.y + padHeight[3 * finger + 2] / 2.0;
      vertex = tilt[3 * finger + 2] * vertex;
      vertex.y = vertex.y + padHeight[3 * finger + 1] / 2.0;
    case 1:
      vertex.y = vertex.y + padHeight[3 * finger + 1] / 2.0;
      vertex = tilt[3 * finger + 1] * vertex;
      vertex.y = vertex.y + padHeight[3 * finger + 0] / 2.0;
    case 0:
      vertex.y = vertex.y + padHeight[3 * finger + 0] / 2.0;
      vertex = tilt[3 * finger] * vertex;
      vertex.x = vertex.x - chirlt * shiftPad[finger].x;
      vertex.y = vertex.y + shiftPad[finger].y;
  }

  vertex = aimSpin * vertex;

  gl_Position = vec4(vertex.xy / (0.25 * vertex.z + 1.0), vertex.z, 1.0);
}`

export default VSHADER_SOURCE

```

![falanges](img/pads.jpg "falanges")

`gl_InstanceID` é uma variável mantida pela api que identifica qual instância a função `main` está sendo executada. Foram feitas 15 instâncias, uma para cada falange, cada uma possui 14 vértices, produzindo 210 `label`s.