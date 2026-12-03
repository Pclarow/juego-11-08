# Sonidos de los Animales — juego de audio

**Experiencia educativa interactiva · Unidad 1: Interfaces Sonoras**  
Taller de Diseño de Interfaces · Universidad Adolfo Ibáñez · 2026 · Prof. Jorge Forero  
**Autor:** Pedro Claro

▶️ **Jugar:** https://pclarow.github.io/juego-11-08/  
🎬 **Video demostrativo:** https://pclarow.github.io/videos-proyectos/videos-livianos/sonidos-de-los-animales.mp4  
📁 **Portafolio:** https://pclarow.github.io/Portafolio-Pedro-Claro/

## Descripción

Juego web donde **el sonido es la mecánica principal**. Hay ocho animales (perro, gato, vaca, oveja, chancho, pato, pollo y león), cada uno con su sonido grabado y editado en `.wav`. Primero se exploran los sonidos y después se juega a adivinar qué animal suena, contra el tiempo.

- **Experiencia abordada:** reconocer algo solo por el oído, sin pistas visuales.
- **Público / contexto:** niños pequeños y familias, como material educativo para aprender los sonidos de los animales jugando en el navegador.

## Objetivos

- Diseñar una interacción donde el audio sea la información principal.
- Editar y preparar material sonoro (recorte, volumen y formato `.wav`).
- Dar respuesta inmediata al usuario: acierto, error, puntaje y tiempo.

## Cómo se juega

1. **Modo Prueba (Explorar):** tocar cada animal para escuchar su sonido.
2. **Modo Juego (Adivinar):** presionar **¡Comenzar Juego!**; suena un animal al azar y hay **10 segundos** para elegir cuál es. Cada acierto suma un punto y pasa al siguiente; un error o el fin del tiempo termina la partida y muestra el puntaje final.

## Tecnologías

- HTML, CSS y JavaScript.
- Elemento `Audio` de HTML5 para reproducir los `.wav` (precargados al abrir la página).
- **Web Audio API** para los sonidos de acierto y error, generados con osciladores.
- Temporizador en JavaScript para la cuenta regresiva.
- GitHub Pages.

## Cómo ejecutarlo

Abrir https://pclarow.github.io/juego-11-08/ (con sonido activado). Para correrlo en local: descargar el repositorio y abrir `index.html` en el navegador; la carpeta `sonidos/` debe quedar junto al archivo.

## Cómo funciona

```mermaid
flowchart TD
  A["Inicio"] --> B{"Modo"}
  B -->|"Explorar"| C["Tocar animal"] --> D["Suena su .wav"]
  B -->|"Juego"| E["Suena un animal al azar"]
  E --> F["El jugador elige en 10 s"]
  F -->|"acierta"| G["+1 punto y sonido de acierto"] --> E
  F -->|"falla o se acaba el tiempo"| H["Sonido de error y puntaje final"] --> I["Jugar nuevamente"]
```

## Proceso

1. **Recolección y edición del sonido:** ocho grabaciones recortadas y normalizadas en `.wav`.
2. **Primer prototipo:** botones que solo reproducían cada sonido (hoy es el Modo Prueba).
3. **Iteración:** se agregó el modo juego con sonido al azar, puntaje y temporizador para que hubiera un desafío.
4. **Diseño visual:** animales dibujados en SVG con estilo de caricatura y colores fuertes, para un público infantil.
5. **Corrección (diciembre):** el cerdo no sonaba porque el código buscaba `cerdo.wav` y el archivo se llama `chancho.wav`; se corrigió la ruta.

Historial de cambios: https://github.com/Pclarow/juego-11-08/commits/main

## Archivos

```
juego-11-08/
├── README.md
├── index.html      juego completo (HTML, CSS y JS)
└── sonidos/        8 sonidos de animales en .wav
```
