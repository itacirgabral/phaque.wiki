O módulo webgl é responsável por receber os parâmetros da configuração de mão e desenhar na tag `canvas` o modelo 3D correspondente. A configuração é verbosa e exige vários passos.

```javascript
const canvas = document.getElementById('handgl')
const gl = canvas.getContext('webgl2')
window.gl = gl
gl.viewport(0, 0, gl.canvas.width, gl.canvas.height)
gl.clearColor(0.9, 0.9, 0.9, 1.0)

gl.vs = gl.createShader(gl.VERTEX_SHADER)
gl.shaderSource(gl.vs, VSHADER_SOURCE)
gl.compileShader(gl.vs)

gl.fs = gl.createShader(gl.FRAGMENT_SHADER)
gl.shaderSource(gl.fs, FSHADER_SOURCE)
gl.compileShader(gl.fs)

gl.exe = gl.createProgram()
gl.attachShader(gl.exe, gl.vs)
gl.attachShader(gl.exe, gl.fs)
gl.linkProgram(gl.exe)

gl.enable(gl.CULL_FACE)
gl.enable(gl.DEPTH_TEST)
```
No trecho acima os shaders são compilados e carregados na memória de vídeo formando um executável. Depois o vetor de dados que serão processados e criado e preenchido

```javascript

gl.vao = gl.createVertexArray()
gl.bindVertexArray(gl.vao)

gl.vb = gl.createBuffer()
gl.bindBuffer(gl.ARRAY_BUFFER, gl.vb)
gl.bufferData(gl.ARRAY_BUFFER, vertexSequence, gl.STATIC_DRAW)

gl.att = {}
gl.att.label = gl.getAttribLocation(gl.exe, 'label')
gl.enableVertexAttribArray(gl.att.label)

gl.vertexAttribPointer(gl.att.label, 1, gl.FLOAT, false, vertexSequence.BYTES_PER_ELEMENT, 0)

gl.useProgram(gl.exe)
gl.bindVertexArray(gl.vao)
```

O ponteiro para todas as variáveis globais são salvos para depois serem usados para alocar novos dados:

```javascript
gl.uni = {}

gl.uni.vertexCoordinates = gl.getUniformLocation(gl.exe, `vertexCoordinates`)
gl.uniform3fv(gl.uni.vertexCoordinates, vertexCoordinates)

gl.uni.padHeight = gl.getUniformLocation(gl.exe, `padHeight`)
gl.uniform1fv(gl.uni.padHeight, padHeight)

gl.uni.shiftPad = gl.getUniformLocation(gl.exe, `shiftPad`)
gl.uniform2fv(gl.uni.shiftPad, shiftPad)

gl.uni.currentFinger = gl.getUniformLocation(gl.exe, `currentFinger`)
gl.uniform1i(gl.uni.currentFinger, 0)

gl.uni.fingerEditing = gl.getUniformLocation(gl.exe, `fingerEditing`)
gl.uniform1i(gl.uni.fingerEditing, 0)

gl.uni.chirlt = gl.getUniformLocation(gl.exe, `chirlt`)
gl.uniform1f(gl.uni.chirlt, 1.0)

gl.uni.aimSpin = gl.getUniformLocation(gl.exe, 'aimSpin')

gl.uni.tilt = []
for (let i = 0; i < 15; i++) {
  gl.uni.tilt[i] = gl.getUniformLocation(gl.exe, `tilt[${i}]`)
}
```
Se houver [alterações](hadChanged) nas variáveis globais, elas serão atualizadas com `gl.uniform` específicos para cada tipo de dados. São estas variáveis que o usuário controle pelo gamepad. Por último a função de desenho é exportada:

```javascript
gl.draw = function gldraw () {
  gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT)
  gl.drawArraysInstanced(gl.TRIANGLE_STRIP, 0, 14, 15)
}

export default function (hand) {
  // (...)
  if (needDraw) {
    gl.draw()
  }
}
```