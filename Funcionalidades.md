# Funcionalidades

## index.php

- Formulario para introducir nombre de jugador.
- Select para nivel de dificultad.
- Botón para iniciar el juego.
- Validación de nombre (campo obligatorio).

## play.php

- Selección aleatoria de frase según dificultad.
- Countdown 3,2,1.
- Resalta la letra actual.
- Contabiliza letras correctas e incorrectas.
- Envía puntuación y nombre a `gameover.php`.

## gameover.php

- Muestra puntuación final.
- Opción de registrar el récord en ranking.
- Redirige a `ranking.php`.

## ranking.php

- Muestra ranking de puntuaciones en formato zebra.
- Resalta última puntuación registrada.
