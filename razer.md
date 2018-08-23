![gamepad](img/razer.jpg "Gamepad")
A função `navigator.getGamepads` retorna um array contendo o estado dos gamepads ligados ao dispositivo, o mesmo controle pode apresentar relações diferentes entre botões e atributos dependendo do navegador e sistema operacional.

O trabalho deste módulo é construir uma relação mais semântica entre os botões apertados e os atributos enviados aos próximos subsistemas, desacoplando assim a marca do gamepad e seu ambiente da intensão de movimento.

```javascript
const padMap = {
  alpha, beta, gamma, eta,
  theta, phi,
  spin,
  in, out,
  antiClockWise, clockWise,
  imgInc, imgDec,
  save, reset
}
```

Módulos possuem escopo separado do global, suas variáveis são locais a menos que explicitamente exportadas. A função é executada dentro do `mainloop` 60 vezes por segundo, para evitar o coletor de lixo a função não cria um novo objeto, ela atualiza os valores da variável local `padMap` passada por referência.

```javascript
const halfPI = Math.PI * 0.5

export default function () {
  const pads = navigator.getGamepads()
  if (pads[0]) {
      padMap.alpha = halfPI * pads[0].buttons[7].value, // R2
      padMap.beta = halfPI * pads[0].buttons[6].value, // L2
      padMap.gamma = halfPI * pads[0].axes[1], // LaV
      padMap.eta = halfPI * pads[0].axes[0], // LaH
      padMap.theta = halfPI * pads[0].axes[2], // RaH
      padMap.phi = halfPI * pads[0].axes[3], // RaV
      padMap.spin = halfPI * (pads[0].buttons[7].value - pads[0].buttons[6].value),
      padMap.in = pads[0].buttons[10].pressed,
      padMap.out = pads[0].buttons[11].pressed,
      padMap.antiClockWise = pads[0].buttons[4].pressed,
      padMap.clockWise = pads[0].buttons[5].pressed,
      padMap.imgInc = pads[0].buttons[12].pressed,
      padMap.imgDec = pads[0].buttons[13].pressed,
      padMap.save = pads[0].buttons[1].pressed,
      padMap.reset = pads[0].buttons[2].pressed
  }
  return padMap
}
```