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
Os navegadores suportam a função de ocupar a tela toda, porém essa disposição deve ser invocada através de uma interação do usuário, não é possível fazer automaticamente durante o carregamento, isto evita possíveis abusos.