# ⚠️ **Gestión de Errores**

> El proyecto incluye manejo de errores y situaciones especiales para mejorar la experiencia del usuario.

---

## 🚫 **`error404.php`**

📄 Página mostrada si el usuario intenta acceder a una ruta **inexistente**.

- 🔗 Contiene **enlaces útiles** a `index.php` y `ranking.php`.  
- 🛑 Retorna **HTTP 404**.  

---

## 🛡️ **`error403.php`**

🔒 Página mostrada si el usuario intenta **abrir `gameover.php` directamente**.

- 🛑 Retorna **HTTP 403**.  
- 🎨 Personalizada con **temática Pokémon**, manteniendo la estética retro.  

---

## 🖥️ **Navegador sin JavaScript**

💡 Mensajes visibles en `index.php` y `play.php` para usuarios con JS deshabilitado.

- ❌ Botón **“Jugar” deshabilitado** si JavaScript no está habilitado.  
- ⚠️ Notificación clara para guiar al jugador sobre la necesidad de JS.  

---

🧠 *El manejo de errores asegura una experiencia consistente, guiando al usuario incluso en situaciones inesperadas.*