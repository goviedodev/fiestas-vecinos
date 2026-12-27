# Fiestas vecinos

App mobile-first, de un solo usuario, para registrar las fiestas ruidosas de los vecinos (2 de partida, ampliable): fecha, hora de inicio (exacta o aproximada), hora de término y ruidos molestos. Los datos se exportan para analizarlos con otras herramientas.

## Stack

- React + Vite + TypeScript (`src/react-app`)
- Hono sobre Cloudflare Workers (`src/worker/index.ts`)
- Base de datos: Cloudflare D1 (todos los datos viven ahí)
- Cuenta de Cloudflare: gonzalo.oviedo.dev@gmail.com
- Este proyecto tiene `wrangler.json`, así que se usa Wrangler y no `cf`.

## Decisiones tomadas

- **100% mobile first.** Todo se diseña primero para celular.
- **Login:** un solo código de 5 números, con teclado tipo celular. Un solo usuario.
- **Vecinos:** 2 de partida; se pueden agregar más.
- **Ruido molestos:** sí/no, más una lista de etiquetas configurables (por ejemplo gritos) que se seleccionan.
- **Cada registro guarda automáticamente la fecha y hora en que fue creado.**
- **Exportación:** CSV o JSON, de todos los registros o solo de un vecino.

## Decisiones caras de cambiar

- D1 como base de datos.
- Etiquetas de ruido configurables.

## Backlog

Las historias están en el tracker, no en archivos. Orden: 1 stack publicado con D1; 2 registrar y listar una fiesta (esqueleto usable); luego login, vecinos, ruido y etiquetas, hora aproximada, iniciar y cerrar después, editar/borrar, filtrar por vecino y exportar.

## Flujo de trabajo

- `/backlog` para dividir ideas, `/story` para refinar una historia, `/pair` para construirla con tests, un paso a la vez.
- Nunca hacer commit: avisar y sugerir el mensaje; el commit lo hace el usuario.
- No inventar requisitos; si falta información, preguntar.
- El usuario habla español.
