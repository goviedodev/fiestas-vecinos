# Fiestas vecinos

App mobile-first para registrar las fiestas ruidosas de los vecinos: fecha, hora de inicio (exacta o aproximada), hora de término y ruidos molestos. Los registros se pueden exportar para analizarlos con otras herramientas.

> **Estado:** en desarrollo. Por ahora el repo tiene solo la base del proyecto (plantilla de Cloudflare). Las funciones de abajo son el plan, no lo que ya existe.

## Qué hará

- Registrar una fiesta con fecha, hora de inicio y hora de término.
- Marcar la hora de inicio como aproximada.
- Abrir un registro cuando empieza la fiesta y cerrarlo después con la hora de término.
- Elegir el vecino (2 de partida, se pueden agregar más).
- Marcar si hubo ruidos molestos (sí o no) y elegir etiquetas configurables, como gritos.
- Guardar automáticamente la fecha y hora de creación de cada registro.
- Editar o borrar registros y filtrar por vecino.
- Exportar todo, o solo un vecino, en CSV o JSON.
- Entrar con un código de 5 números, con teclado tipo celular. Es un solo usuario.

Se diseña primero para celular.

## Stack

- [React](https://react.dev/) + [Vite](https://vite.dev/) + TypeScript (`src/react-app`)
- [Hono](https://hono.dev/) sobre [Cloudflare Workers](https://developers.cloudflare.com/workers/) (`src/worker`)
- [Cloudflare D1](https://developers.cloudflare.com/d1/) para los datos

## Desarrollo

```bash
npm install
npm run dev      # servidor local
npm run lint     # revisa el código
npm run check    # compila y prueba el deploy sin publicar
npm run deploy   # publica en Cloudflare Workers
```

Este proyecto usa Wrangler (`wrangler.json`) para Cloudflare.

## Cómo se trabaja

El proyecto se construye historia por historia con las skills de [hola-ai](https://github.com/nschurmann/hola-ai) incluidas en `.claude/skills`:

- `/backlog` divide una idea en historias de usuario.
- `/story` agrega criterios de aceptación y un plan a una historia.
- `/pair` implementa la historia con tests, un paso a la vez.

Las instrucciones para el agente están en [CLAUDE.md](CLAUDE.md).
