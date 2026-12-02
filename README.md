# Prototipo de Juego 2D estilo Run-and-Gun (Universo John Wick)

Prototipo de videojuego 2D en **JavaScript**, **HTML/CSS** y **WebGL 2** inspirado en el combate de *John Wick* y la acción lateral de *Metal Slug*, ambientado en un callejón lluvioso de estilo *neo-noir* con oleadas de enemigos.

## Enlace del repositorio
https://github.com/pinzonandres584-beep/prototipo-juego-john-wick

## Arquitectura y organización
El proyecto sigue una arquitectura **Modelo-Vista-Controlador (MVC)** con cada clase en su propio archivo y módulos ES de JavaScript:

* `models/`: 10 clases del dominio (incluyendo interfaces, clases abstractas, personaje, armas, habilidad, tienda, refugio/hotel y facción).
* `controllers/`: controladores encargados de la lógica de misiones, combate, economía, refugio/habilidades y persistencia.
* `views/`: renderizador 2D con **WebGL 2** y shaders GLSL ES 3.00 para el escenario del callejón, lluvia, personajes y proyectiles.
* `patterns/`: implementación del patrón **Singleton** para el estado global del juego.
* `diagramas/`: diagramas digitalizados de clases y casos de uso.

## Conceptos clave de POO y patrones
* **Interfaces:** `ICombatiente`, `IPersistible`.
* **Clases abstractas:** `BaseOperaciones`, `Habilidad`.
* **Patrones de diseño:** MVC y Singleton (`GameStateSingleton`).

## Cómo ejecutarlo localmente
Abre una terminal dentro de la carpeta del proyecto e inicia un servidor local (por ejemplo, `python -m http.server 8000`) y visita `http://localhost:8000` en un navegador compatible con WebGL 2.
