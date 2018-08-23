`mainloop.js` é responsável por criar o loop de jogo. O ambiente de execução do javascript é construído para ser não bloqueante e com chamadas de eventos. Porém esta não é a dinâmica mais apropriada.

* O gamepad não possui eventos, é necessário executar uma função periodicamente para fazer a leitura dos botões pressionados.
* As animações precisam ser construídas discretamente desenhando cada frame na tag canvas

```javascript
import gamepad from './razer.js'
import framer from './framescene.js'
import drawgl from './webgl.js'

let snapad
let scene
let hand

// make *loop to rAF
const ml = ( _ => {
  const gen = function * () {
    while (true) {
      // pause-resume generator
      yield

      // read gamepad
      snapad = gamepad()

      // articulate interface
      scene = framer()
      hand = scene(snapad)

      // webgl draw
      drawgl(hand)

      // loop
      window.requestAnimationFrame(ml)
    }
  }
  
  const _ml = gen()
  _ml.next()
  
  return e => _ml.next(e)
})()
```

`snapad` é uma leitura da configuração que se encontra o gamepad. `scene` é uma função que interpreta os estados da interface de controle do gamepad em uma nova configuração de mãos. `hand` é um json que representa as posições e ângulos das falanges de uma mão e será desenhando na tag canvas pela função `drawgl`.

## 60FPS
`requestAnimationFrame` executa a função `gl` na próxima vez que a tela for atualizada, isto pode acontecer a cada cerca de 16 milissegundos. Se o navegador estiver sobrecarregado pode levar mais tempo, se possuir um monitor com uma taxa de atualização melhor pode levar menos tempo.

Esta função garante que não serão gastos processamentos com atualizações que não serão desenhadas na tela.