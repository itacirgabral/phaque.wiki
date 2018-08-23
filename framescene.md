O arquivo `framescene.js` é responsável pela interface de interação com o usuário através do gamepad, em cada cena o conjunto de botões acionados podem disparar eventos diferentes daqueles pelos mesmos botões em outra cena, especificamente alguns eventos são responsáveis por levar a interface para cenas diferentes e outros por definir alguns atributos necessários para a renderização.

Há 3 cenas: `pickFinger`, `snailFinger` e `aimHand`. Que são armazenadas num vetor e exportado aquele elemento do índice igual a `currentRender`. O [loop principal](mainloop), várias vezes por segundo, passa como parâmetro uma leitura do gamepad e espera como retorno um [conjunto de ângulos e posições](handangles).

## MaKe Holder Sensor
Optou-se por disparar o evento de apertar ao se soltar o botão, com as altas taxas de atualização provavelmente o evento seria disparado várias vezes mesmo num clique rápido para um humano.
```javascript
function mkhs (callback) {
  let lastSignal = false
  return function holderSensor (signal) {
    if (lastSignal && !signal) {
      callback()
    }
    lastSignal = signal
  }
}
```

## Framer
A função a seguir, apesar de pequena, é a principal. Ela espera um vetor de configuração, contendo um botão a ser esperado e uma função a ser executada com o valor deste botão, e uma leitura do gamepad.
```javascript
const mkScene = handlers => snapad => {
  for (const hdl of handlers) {
    hdl.sensor(snapad[hdl.key])
  }
  return hand
}
```
Exemplo de configuração:
```javascript
const handleResetAll = {
  key: 'reset',
  sensor: mkhs(() => {
    hand.spin = 0
    hand.phi = 0
    hand.theta = 0
    hand.currentFinger.id = 0
    hand.currentFinger.editing = false
    hand.fingers.forEach(e => {
      e.angles.alpha = 0
      e.angles.beta = 0
      e.angles.gamma = 0
      e.angles.eta = 0
    })
    currentRender = 0
    currentFinger = 0
    console.log(`reset all`)
  })
}
```

## `pickFinger`
Cena em que se escolhe qual dos dedos está selecionado. Dela podemos editar os ângulos o dedo específico ou a direção que o pulso aponta.

| botão | descrição |
| --- | --- |
| in | cena `snailFinger` |
| out | cena `aimHand` |
| antiClockWise | dedo à anti horário |
| clockWise | dedo à horário |
| imgInc | altera a imagem |
| imgDec | desaltera a imagem |
| save | baixa json |
| resetAll | reinicia |

## `snailFinger`
Cena em que botões analógicos são usados para configurar os ângulos de um dedo.

| botão | descrição |
| --- | --- |
| out | cena `pickFinger` |
| alpha | recolhe alpha |
| beta | recolhe beta |
| gamma | recolhe gamma |
| eta | recolhe eta |
| save | baixa json |
| resetAll | reinicia |

## `aimHand`
Cena em que a direção que a mão aponta é definida.

| botão | descrição |
| --- | --- |
| in | cena `pickFinger` |
| clockWise | mão direita |
| antiClockWise | mão esquerda |
| theta | recolhe theta |
| phi | recolhe phi |
| spin | recolhe spin |
| save | baixa json |
| reset | reinicia direção do pulso|