# Bolón de nieve

Juego 3D de mundo abierto en el navegador: empuja una bola de nieve que crece y pesa más, maneja vehículos, cumple encargos y escapa de la policía de Villa Nevada.

## Jugar en tu computadora

Abre `public/index.html` en el navegador, o levanta un servidor:

```
npx serve public
```

## Publicar en Render

1. Sube esta carpeta a un repositorio de GitHub.
2. En Render: **New > Blueprint** y elige el repositorio. Render lee `render.yaml` y crea el sitio estático.

También puedes usar **New > Static Site** con *Build Command* vacío y *Publish Directory* `public`.

Cada `git push` a la rama principal vuelve a publicar el juego.

## Controles

| Tecla | Acción |
|---|---|
| WASD y mouse | Moverte y girar la cámara |
| E | Empujar, subir o bajar, vender |
| Clic o F | Lanzar bola de nieve |
| Mayús | Correr |
| Espacio | Saltar, freno de mano o turbo |
| B | Bola nueva |
| R | Radio |
| M o Esc | Mapa y pausa |

Hecho con [three.js](https://threejs.org) 0.159 (licencia MIT). El avance se guarda en el navegador de cada jugador.
