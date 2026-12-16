# Claude Code en Visual Studio Code · guía esencial

<img src="img/logo-sanluis.png" alt="Centro San Luis" width="200">

**Formación inicial · Centro San Luis · curso 2026-27 · Juan Carlos San Román**

> **Declaración de uso de IA · Nivel naranja.** La IA ha servido para organizar el material y los ejercicios; el profesorado ha revisado el contenido.

Esta versión reduce los apuntes originales para centrarse en lo imprescindible: cómo funciona el entorno de Claude Code, qué hace cada herramienta y cuándo conviene utilizarla.

## Contenido

- Entorno, modelos, esfuerzo y modos de trabajo.
- Primer proyecto, revisión de cambios y CLAUDE.md.
- Contexto, sesiones, comandos slash y skills.
- Terminal y plugins.
- Permisos, hooks, MCP y subagentes.
- Laboratorios prácticos con el simulador integrado.

No incluye el taller largo de creación de proyectos. Las ideas necesarias para organizar un proyecto nuevo siguen presentes dentro de las unidades esenciales.

## Usarlo

### En línea

Abre los [apuntes en GitHub Pages](https://jc-csl.github.io/Apuntes_interactivos_claude_code_asir/).

### En local

Clona el repositorio y entra en su carpeta:

```bash
git clone https://github.com/jc-csl/Apuntes_interactivos_claude_code_asir.git
cd Apuntes_interactivos_claude_code_asir
```

Abre `index.html` directamente en el navegador. No necesita servidor ni conexión.

- <kbd>P</kbd> presenta las diapositivas.
- <kbd>F</kbd> activa pantalla completa.
- <kbd>S</kbd> muestra una solución.
- <kbd>Esc</kbd> sale del modo presentación.
- El laboratorio simulado se abre desde el ejercicio más cercano.
- Los laboratorios incluyen la instalación simulada de Claude Code CLI en Windows y prácticas independientes de instalación y uso de Ponytail e Impeccable. No instalan software ni solicitan credenciales.
- En la unidad de skills puedes crear y probar `/github` con un remoto simulado, incluida la detección de conflictos antes de subir.
- **Comprobar** muestra el progreso; **Pista** ayuda con el siguiente paso y **Solución** muestra el recorrido completo.

## Estructura

```text
Apuntes_interactivos_claude_code_asir/
├── index.html    guía reducida y laboratorios
├── lab.js        simulador de Claude Code
├── img/          imágenes del material
└── README.md
```
