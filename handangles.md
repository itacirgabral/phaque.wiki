O trabalho principal deste projeto é transforma um conjunto de ângulos num modelo 3D. A consulta é feita por este objeto que possui a descrição das falanges.

## Dedos
![alfa beta gama](img/alfaBetaGama.jpg "Alfa Beta Gama")
![ni](img/ni.jpg "Ni")
```json
{
  "name": "index",
  "angles": {
    "alpha": 0,
    "beta": 0,
    "gamma": 0,
    "eta": 0
  }
}
```

## Mãos
Uma mão é composta por um vetor com 5 dedos, sua quiralidade (direita ou esquerda), sua posição no espaço, seu ângulo de rotação do pulso (spin) e a latitude (fi) e longitude (teta) que o pulso aponta.
```json
{
  "chirlt": 1,
  "spin": 0,
  "phi": 0,
  "theta": 0,
  "anchor": {
    "x": 0,
    "y": 0,
    "z": 0
  },
  "fingers": []
}
```