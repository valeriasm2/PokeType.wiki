# Gestión de errores

## error404.php

- Mostrada si el usuario accede a una ruta inexistente.
- Contiene enlaces a `index.php` y `ranking.php`.
- Retorna HTTP 404.

## error403.php

- Mostrada si el usuario intenta abrir `gameover.php` directamente.
- Retorna HTTP 403.
- Personalizada con la temática Pokémon.

## Navegador sin JS

- Mensaje visible en `index.php` y `play.php`.
- Botón “Jugar” deshabilitado si JS no está habilitado.
