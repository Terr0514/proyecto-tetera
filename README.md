# Tetera 3D (OpenGL / GLUT) 🫖

Escena 3D interactiva construida con OpenGL y GLUT: una tetera con iluminación, menú contextual (clic derecho) para cambiar figura y tipo de sombreado, y control por teclado y mouse.

## 🛠️ Tecnologías
- C++ con **OpenGL** + **GLUT**
- Proyecto original de **Dev-C++** (Windows) — se incluye el archivo `.dev`

## ▶️ Compilar y ejecutar (Linux)
Necesitas las cabeceras de freeglut:
```bash
# Fedora
sudo dnf install freeglut-devel

g++ main.cpp -o tetera -lglut -lGL -lGLU
./tetera
```

En **Windows (Dev-C++)**: abre `ProyectoTetera .dev` y compila (enlaza `opengl32`, `freeglut`, `glu32`).

## 📌 Estado
✅ Compila y ejecuta en Linux con freeglut (originalmente desarrollado en Windows).

## 👤 Autor
Paco Woo — Práctica de la materia de **Graficación**.
