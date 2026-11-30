<div align="center">

# 🌲 Bosque Oscuro

**Roguelike por turnos en pixel art, jugado en el navegador.**
Entrás, jugás, morís, reintentás.

[![Jugar](https://img.shields.io/badge/jugar-en_el_navegador-2d6a4f?style=for-the-badge&logo=vercel&logoColor=white)](https://game-topaz-eta-53.vercel.app)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![License: MIT](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

<img src="docs/img/partida.png" alt="Partida de Bosque Oscuro" width="820" />

</div>

---

Un cazador errante entra al Monte Oscuro, un bosque que perdió la luz. **10 zonas generadas al azar, muerte permanente**, y una partida completa dura entre 5 y 10 minutos.

Ver [`salamanca-diseno.md`](./salamanca-diseno.md) para el documento de diseño completo.

## ✨ Puntos técnicos destacados

- **Motor propio** sobre Three.js: framebuffer de pixel art, mapa de luz (la antorcha ilumina el bosque), planificador de turnos y escenas.
- **Determinista**: todo el azar sale de una semilla (RNG propio), lo que permite **tests reproducibles**, simulación y desafío diario.
- **Generación procedural** de zonas, **campo de visión (FOV)** y mapa de distancias para la IA de los enemigos.
- **Enemigos con velocidades distintas** (lenta, normal, rápida) resueltas por un sistema de acciones acumuladas.
- **Datos, no código**: enemigos, ítems y balance viven en tablas editables.
- **Bot headless de balance** (`npm run simulate`) que juega miles de partidas para medir la dificultad.
- Tests de combate, FOV, generación, ítems, RNG, guardado y victoria.

## 🏗️ Arquitectura

```mermaid
flowchart TB
    IN[⌨️ Input] --> SC[Escenas<br/>intro · play · mapa · ayuda · game over]
    SC --> ST[step.ts<br/>aplica la acción del jugador]
    ST --> TU[turns.ts<br/>scheduler de enemigos por velocidad]
    TU --> AI[IA de enemigos<br/>mapa de distancias]
    TU --> CB[combat.ts]
    ST --> FOV[FOV · campo de visión]
    GEN[dungeon/<br/>generación procedural] --> STATE[(state.ts<br/>estado + semilla RNG)]
    ST --> STATE
    STATE --> R[Renderer Three.js<br/>framebuffer pixel art + lightmap]
    STATE --> SAVE[(storage/save.ts<br/>localStorage)]
    SIM[tools/simulate.ts<br/>bot headless] -.usa.-> ST
```

```mermaid
stateDiagram-v2
    [*] --> Intro
    Intro --> Jugando: cualquier tecla
    Jugando --> Mapa: M
    Mapa --> Jugando
    Jugando --> Ayuda: ?
    Ayuda --> Jugando
    Jugando --> Jugando: siguiente zona (1..10)
    Jugando --> GameOver: vida = 0
    Jugando --> Victoria: zona 10 superada
    GameOver --> Jugando: reinicio inmediato
    Victoria --> Intro
```

## 🎮 Jugar

```sh
npm install
npm run dev
```

Abrí la URL que imprime Vite (por defecto `http://localhost:5173`). Requiere un navegador con soporte WebGL.

### Controles

| Tecla | Acción |
|---|---|
| Flechas / WASD / HJKL | Moverse; moverse hacia un enemigo lo ataca |
| Espacio / `.` | Esperar un turno |
| Enter / `>` | Bajar la escalera |
| 1 · 2 · 3 | Usar el objeto del cinturón |
| M | Ver el mapa completo del piso |
| ? | Ayuda |
| Q | Pausar |

## 🛠️ Desarrollo

```sh
npm install
npm run dev         # servidor de desarrollo de Vite
npm run build       # genera dist/ (sitio estático)
npm run preview     # sirve el build de dist/ localmente
npm run typecheck
npm test
npm run simulate    # bot headless para medir balance (ver tools/simulate.ts)
```

## 📄 Licencia

MIT — ver [`LICENSE`](./LICENSE).

---

<div align="center">
Hecho por <a href="https://github.com/Felipe2194">Felipe Giovanardi</a> · <a href="https://www.linkedin.com/in/felipe-giovanardi/">LinkedIn</a> · <a href="https://portfolio-theta-sandy-58.vercel.app/">Portfolio</a>
</div>
