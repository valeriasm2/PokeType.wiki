# ⚙️ **Funcionalidades del Proyecto**

> Este juego combina mecánicas retro con elementos dinámicos y visuales llamativos.  
> A continuación se detallan las funcionalidades de cada módulo principal:

---

## 🕹️ **`index.php`**

✨ **Pantalla inicial del juego**, donde el jugador configura su experiencia.

- 🧑‍💻 Formulario para introducir **nombre del jugador**.  
- 🎚️ Select para elegir el **nivel de dificultad**.  
- ▶️ Botón para **iniciar el juego**.  
- 🧩 **Validación** del campo nombre (obligatorio antes de continuar).  

---

## ⚡ **`play.php`**

🔥 **Zona de acción del juego**, donde se mide la velocidad y precisión del jugador.

- 🎲 **Selección aleatoria** de frase según dificultad.  
- ⏳ **Cuenta regresiva**: 3... 2... 1... ¡Comienza!  
- 🔤 **Resaltado dinámico** de la letra actual.  
- ✅ Contabiliza **letras correctas**.  
- ❌ Contabiliza **errores** o letras incorrectas.  
- 📤 Envía la **puntuación y el nombre** a `gameover.php`.  

---

## 💀 **`gameover.php`**

🏁 **Pantalla de resultados finales**.

- 🧮 Muestra la **puntuación final** del jugador.  
- 🏆 Opción para **registrar el récord** en el ranking.  
- 🔁 Permite **redirigir al ranking** (`ranking.php`).  

---

## 🏅 **`ranking.php`**

📜 **Tabla de clasificaciones** para mostrar los mejores jugadores.

- 🪶 Visualización del **ranking de puntuaciones** con formato tipo “zebra”.  
- 🌟 **Resalta la última puntuación registrada**.  
- 💫 Presentación coherente con la paleta retro del juego.  

---

🧠 *Cada archivo cumple un rol dentro del flujo de juego, desde la configuración hasta la competencia y la recompensa visual del ranking final.*
