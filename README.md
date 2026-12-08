# Asteroides en OpenGL

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

Proyecto final de Graficación por Computadora (LCC, Universidad de Sonora), de Enrique Giottonini y
Miguel Navarro. El programa lee modelos de forma de asteroides reales y otros objetos 3D, los proyecta con
matrices de 4×4 escritas a mano (proyección ortogonal sobre un plano e isométrica) y los dibuja en
alambre con OpenGL y GLUT.

> **In English:** a computer graphics final project in C. It reads shape models of real asteroids
> (Itokawa, Eros, Mathilde, Geographos) and OBJ meshes, projects them with hand-written 4×4 matrices
> (orthographic and isometric) and draws them as wireframes with OpenGL/GLUT.

<!-- TODO: agregar una captura de pantalla, p. ej. docs/itokawa.png -->

## Modelos incluidos

| Archivo | Objeto |
|---|---|
| `OBJETOS-3D/itokawa_f0049152.tri` | Asteroide 25143 Itokawa (lista de triángulos) |
| `OBJETOS-3D/eros022540.tab` | Asteroide 433 Eros |
| `OBJETOS-3D/253mathilde.tab` | Asteroide 253 Mathilde |
| `OBJETOS-3D/1620geographos.tab` | Asteroide 1620 Geographos |
| `OBJETOS-3D/QueSoy1.obj`, `OBJETOS-3D/QueSoy2.obj` | Una calavera y un cactus (OBJ) |

## Cómo correrlo

Necesitas `gcc` y freeglut (OpenGL, GLU y GLUT). En Ubuntu:

```bash
sudo apt install build-essential freeglut3-dev
```

Después:

```bash
make run    # compila main.c y utils.c, y abre la ventana
make test   # compila y corre test.c
```

Para ver otro modelo, cambia `filename` en `main.c` (por ejemplo `filename = eros;`) y vuelve a correr
`make run`.

El `Makefile` enlaza con `-lGL -lGLU -lglut`, así que está pensado para Linux.

## Estructura

```
main.c      <- abre la ventana y elige el modelo
utils.c/.h  <- lectura de archivos, matrices de proyección y dibujo
test.c      <- pruebas de las funciones de utils.c
OBJETOS-3D/ <- modelos 3D
```

El reporte del proyecto está en [ProyectoFinal_GraficacionComputadora.pdf](ProyectoFinal_GraficacionComputadora.pdf).

## Licencia

El código de este repositorio usa la licencia [GPL-3.0](LICENSE).
