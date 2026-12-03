# Compuertas Logicas - Plataforma Educativa de Lógica Digital

Plataforma web educativa construida con **HTML5, CSS3 y JavaScript puro (Vanilla JS)** para evaluar expresiones booleanas, generar tablas de verdad paso a paso, simular circuitos lógicos en tiempo real y practicar con ejercicios interactivos.

## 🖼️ Vista previa

![Interfaz de LogiSimJS](COMPUERTASLOGICAS.png)

> *Nota: Guarda tu captura de pantalla como `screenshot.png` en la raíz del repositorio (o cambia la ruta por la ubicación de tu imagen).*

## Características principales

1. **Evaluador de Expresiones Booleanas (AST)**
   - Soporta operadores en texto (`AND`, `OR`, `NOT`, `NAND`, `NOR`, `XOR`, `XNOR`) y símbolos (`·`, `*`, `+`, `'`, `!`, `^`, `~`), además de multiplicación implícita (`AB`) y barras superiores de negación.
   - Teclado rápido para insertar variables (`A`, `B`, `C`, `D`), paréntesis, operadores y aplicar barra superior.
   - Vista previa algebraica en tiempo real y validación clara de errores de sintaxis.

2. **Generador Automático de Tabla de Verdad**
   - Detecta automáticamente de **1 a 4 variables** y genera las $2^n$ combinaciones binarias.
   - Muestra columnas intermedias paso a paso (sub-expresiones) junto con el resultado final resaltado (`1` y `0`).
   - Permite hacer clic en cualquier fila para cargar esos valores en el circuito y exportar la tabla en formato CSV.

3. **Visualizador Gráfico del Circuito (SVG Interactivo)**
   - Dibuja dinámicamente el diagrama de compuertas lógicas estándar conectadas por cables.
   - Interruptores interactivos (`A`, `B`, `C`, `D`) que actualizan en vivo el estado de las señales (activo vs. inactivo) y el LED de salida.

4. **Modo Ejercicios de Práctica (Quiz)**
   - Genera ejercicios aleatorios por nivel de dificultad para completar la tabla de verdad.
   - Califica cada fila, muestra el puntaje y despliega una explicación paso a paso de la solución.

## 🚀 Uso rápido

No requiere instalación ni dependencias de compilación:

1. Clona o descarga este repositorio.
2. Abre `index.html` directamente en tu navegador web favorito.

```bash
git clone  https://github.com/Pablo-ProfeTechMike/Compuertas-Logicas.git
cd Compuertas Logicas Digital
```

## 🛠️ Tecnologías

- **HTML5**
- **CSS3** (diseño responsivo, modo claro/oscuro y cuadrícula de ingeniería)
- **JavaScript (ES6+)** con analizador léxico/sintáctico basado en árbol de sintaxis abstracta (AST) y renderizado SVG dinámico

## 📄 Licencia

Este proyecto es de uso educativo y libre. ¡Siéntete libre de mejorarlo, adaptarlo o compartirlo!
