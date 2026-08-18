# Bitácora de IA

Usamos IA (Claude) para comprobar el codigo en javascript `js/main.js` y `js/validation.js`, agregando interactividad real sobre el `index.html` de HW04, necesitabamos ver que estuviera correctamente conectado. Ademas ayudo a redactar esta bitacora.

**Funciones generadas con IA:**
- `setupLiveSearch()` — filtra las tarjetas de película en tiempo real comparando `card.dataset.title` con lo que se escribe en el buscador.
- `setupSignupValidation()` + `validation.js` — valida nombre, correo y contraseña con mensajes de error visibles (sin `alert()`), usando expresiones regulares y comprobaciones de longitud.
- `setupKeyboardShortcut()` — atajo `Ctrl+K` (o `Cmd+K` en Mac) para enfocar el buscador desde cualquier parte de la página, y `Escape` para limpiarlo.

**Qué no entendimos de inmediato:** por qué había que usar `event.preventDefault()` dentro del listener de `keydown` para `Ctrl+K` — la IA explicó que en varios navegadores `Ctrl+K` tiene un atajo nativo (por ejemplo, enfocar la barra de direcciones), y sin `preventDefault()` nuestro atajo competiría con el del navegador en vez de reemplazarlo.

**Qué cambiamos después de probarlo:** al inicio la validación solo se ejecutaba al enviar el formulario. Lo cambiamos para que cada campo también se valide con el evento `input` (mientras el usuario escribe), así el mensaje de error desaparece apenas corrige el dato, en vez de quedarse ahí hasta el siguiente envío.
