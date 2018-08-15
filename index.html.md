![setup](https://user-images.githubusercontent.com/6052177/44172882-6854b100-a0ac-11e8-89aa-734e7e14ddfa.jpg)
```html
<!DOCTYPE html>
<html lang="pt-br">
	<head>
		<meta charset="utf-8">
		<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
		<title>phaque</title>
		<link rel="stylesheet" href="stl.css">
		<script type="module" src="mainloop.js"></script>
	</head>
	<body>
		<div id="fullscreen">
		  <button id="clickfullscreen">Full Screen</button>
		</div>
		<canvas id="handgl"></canvas>
 		<img id="display" src="handTest/00.jpg" alt="currentImage">
	</body>
</html>
```
## full screen
Os navegadores suportam a função de ocupar a tela toda, porém essa disposição deve ser invocada através de uma interação do usuário, não é possível fazer automaticamente durante o carregamento, isto evita possíveis abusos. Por isto é necessário criar um botão para o usuário disparar o evento.

## canvas
A tela fica dividida em duas partes, uma possui o canvas, que é onde o webgl acaba desenhando suas imagens. Outra é o desenho de referência

![setup](img/setup.jpg "index.html")