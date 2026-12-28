# Tetera 3D (OpenGL / GLUT)

Escena 3D interactiva construida con OpenGL y GLUT. Muestra una figura sólida (tetera, toro, cubo, esfera, cono, etc.) con iluminación, y permite cambiar la figura y el sombreado desde un menú contextual.

## Captura

![Captura](docs/captura.png)

## Funcionalidades

- Dibujo de varias figuras sólidas: tetera, toro, cubo, esfera, cono.
- Iluminación con luz ambiental, difusa y especular, y materiales configurables.
- **Menú contextual** (clic derecho) para cambiar la figura y el tipo de sombreado (sólido / alámbrico).
- Control por **teclado** (rotación, escala, alternar luz y movimiento) y por **mouse** (arrastrar para rotar).
- Ejes de referencia.

## Cómo funciona

- `dibuja()` configura la cámara (`gluLookAt`, `gluPerspective`) y dibuja la figura actual.
- `luces()` define la posición y los parámetros de la luz.
- `crear_menu()` / `menu()` construyen el menú de GLUT con `glutCreateMenu`, `glutAddMenuEntry` y `glutAttachMenu`.
- `tecladoNormal`, `tecladoEspecial` y `mouse` gestionan la interacción.

## Estructura del proyecto

```
proyecto-tetera/
├── main.cpp              # Todo el programa
├── ProyectoTetera .dev   # Proyecto de Dev-C++ (Windows)
└── ProyectoTetera .layout
```

## Requisitos

- OpenGL + GLUT (freeglut)
- Originalmente desarrollado en **Dev-C++** (Windows)

## Compilar y ejecutar

En Linux (con freeglut):

```bash
sudo dnf install freeglut-devel   # Fedora
g++ main.cpp -o tetera -lglut -lGL -lGLU
./tetera
```

En Windows: abrir `ProyectoTetera .dev` en Dev-C++ y compilar (enlaza `opengl32`, `freeglut`, `glu32`).

## Estado

Compila y ejecuta (probado en Linux con freeglut).

## Autor

Paco Woo — Práctica de la materia de **Graficación**.
