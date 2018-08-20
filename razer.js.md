![gamepad](img/razer.jpg "Gamepad")
A função `navigator.getGamepads` retorna um array contendo o estado dos gamepads ligados ao dispositivo, o mesmo controle pode apresentar relações diferentes entre botões e atributos dependendo do navegador e sistema operacional

Módulos possuem escopo separado do global, suas variáveis são locais a menos que explicitamente exportadas.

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

