# La Mosca 🪰

Juego de La Mosca online entre amigos, cada uno desde su celular, con planilla de puntos compartida en vivo.
Un link, sin cuentas: el que entra elige su nombre y se sienta.

- `index.html`: el juego.
- `config.js`: la configuración de tu proyecto de Firebase (la completás vos).
- `firestore.rules`: las reglas de seguridad para pegar en Firestore.

## Puesta en marcha (una sola vez, ~10 minutos)

### 1. Firebase (la base de datos en vivo)
1. Entrá a https://console.firebase.google.com con tu cuenta de Google → **Crear un proyecto** → nombre `la-mosca` → sin Google Analytics → Crear.
2. Menú izquierdo: **Compilación → Firestore Database → Crear base de datos**.
   - Ubicación: `southamerica-east1 (São Paulo)`.
   - Modo: **producción**. Crear.
3. En Firestore, pestaña **Reglas**: borrá todo, pegá el contenido de `firestore.rules` y tocá **Publicar**.
4. Volvé a la portada del proyecto → ícono **`</>` (Web)** → apodo `mosca` → **sin** Firebase Hosting → Registrar app.
5. Te muestra un bloque `const firebaseConfig = { apiKey: ..., ... }`. Copiá esos valores en `config.js`, reemplazando cada `PEGAR`.

### 2. GitHub Pages (el link)
1. En https://github.com/ToMate15/mosca → **Add file → Upload files** → arrastrá `index.html`, `config.js`, `firestore.rules` y `README.md` → **Commit changes**.
2. **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
3. En un minuto queda en **https://tomate15.github.io/mosca/**. Ese es el link para mandar por WhatsApp.

## Cómo se juega
- Entrá vos primero y tocá **Soy yo** en tu nombre: el primero que se sienta queda como dueño de la mesa (el único que puede anular una mano).
- Cada amigo abre el link y toca **Soy yo** en su nombre. Su lugar queda guardado en ese celu.
- Cualquiera de los sentados toca **Repartir**. Las manos se anotan solas en la **Planilla**.
- Para jugar en vivo con cartas de verdad, usá solo la **Planilla**: se toca la celda y se elige qué hizo cada uno.

## Bueno saber
- Las cartas de cada uno se ven solo en su celu, pero es a confianza (alguien que sepa de programación podría espiar).
- Firestore gratis alcanza de sobra para esto.
- Si alguien cambia de celu o borra los datos del navegador, pierde su lugar: se para el otro desde su celu viejo, o el dueño anula la mano y se vuelve a sentar.
