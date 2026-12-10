# Tobera convergente-divergente

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)

Material docente para la asignatura **Mecánica de Fluidos II** (UNED). Cuaderno interactivo sobre el flujo de un gas ideal en una tobera convergente-divergente, que complementa los capítulos 21 y 22 de A. Crespo, *Mecánica de Fluidos*.

- **▶ Vista de aplicación** (se ejecuta sola, sin código): https://adolfoest.github.io/tobera-convergente-divergente/app/voici/render/tobera_convergente_divergente.html
- **▶ Cuaderno con código** (resultados ya calculados, código modificable): https://adolfoest.github.io/tobera-convergente-divergente/lab/index.html?path=tobera_convergente_divergente.ipynb

Todo se ejecuta **en el navegador** con [JupyterLite](https://jupyterlite.readthedocs.io) y [Pyodide](https://pyodide.org): los estudiantes no necesitan instalar nada.

## Contenido

1. Relaciones del flujo isentrópico y relación área–Mach.
2. Cálculo iterativo del número de Mach a partir de A/A* (Newton-Raphson), con la tabla de iteraciones.
3. Relaciones de la onda de choque normal y cálculo iterativo de M₁ a partir de p₀₂/p₀₁.
4. Regímenes de funcionamiento de la tobera y presiones características.
5. Situación de la onda de choque en la parte divergente, paso a paso.
6. Distribuciones de Mach y presión, exploración interactiva y gasto en función de la presión ambiente.

## Publicación (solo la primera vez)

1. Crear en GitHub el repositorio público `tobera-convergente-divergente` y subir el contenido de esta carpeta a la rama `main`.
2. *Settings → Pages → Source: GitHub Actions*. La web se genera en cada push (pestaña *Actions*).
3. Activar el repositorio en Zenodo (*GitHub* en el menú de usuario de zenodo.org) y crear una *release* `v1.0.0` en GitHub para obtener el DOI.
4. Sustituir `XXXXXXX` en este README por el DOI asignado.

Si modificas el cuaderno, ejecútalo entero (*Run → Run All Cells*) y guárdalo con los resultados antes de subirlo.

## Cómo citar

Esteban Paz, A. (2026). *Tobera convergente-divergente: cuaderno interactivo de flujo isentrópico y onda de choque normal* (v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

## Licencia

Textos y figuras: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es). Código: licencia MIT (ver `LICENSE`).
