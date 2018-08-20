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