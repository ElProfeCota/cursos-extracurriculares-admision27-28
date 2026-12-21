# Cursos extracurriculares válidos para Admisión (educación básica 2027-2028)

Buscador del *Catálogo nacional de cursos extracurriculares para el proceso de admisión en educación básica, ciclo escolar 2027-2028* (USICAMM). En lugar de recorrer las 771 páginas del PDF, se elige:

1. **Estado**
2. **Institución** que imparte el curso
3. **Curso** y sus **horas**

También tiene un buscador por nombre de curso en todo el país y una suma de horas con el rango de puntaje correspondiente.

> Herramienta de consulta **no oficial**. Ante cualquier duda, manda el documento oficial.

## Enlaces oficiales

- Catálogo en PDF: https://usicamm.sep.gob.mx/usicamm_dsk08/2027-2028/catalogos/admision/cat_cursos_extracurriculares_admision_basica_2026_2027.pdf
- Convocatorias USICAMM: https://usicamm.sep.gob.mx/convocatorias
- Consulta oficial de USICAMM: https://cursos-extracurriculares.web.app/

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La página del buscador |
| `cursos.json` | Los datos que usa la página (10,726 cursos, 343 instituciones) |
| `logo.png` | Logo de Maestros Sinaloa que muestra la página |
| `cursos.csv` | Los mismos datos en una tabla que se abre en Excel o Google Sheets: estado, institución, curso, horas |

## Sobre los datos

- Los nombres de cursos, instituciones y horas vienen de la tabla de la consulta oficial de USICAMM, que es la que el propio PDF indica. Se compararon con el PDF por muestreo y coinciden.
- **El catálogo oficial no trae el estado.** La columna de estado se agregó a partir del nombre de cada institución y de fuentes públicas (por ejemplo, perfiles de DataMéxico).
- Seis nombres son genéricos y los usan escuelas de varios estados (por ejemplo, "Centro Regional de Educación Normal"). Esos 578 cursos aparecen como *Sin estado en el catálogo* y se encuentran con el buscador.

## Publicarlo con GitHub Pages

1. Crea un repositorio público en GitHub (por ejemplo, `cursos-admision`).
2. Sube estos archivos: `index.html`, `cursos.json`, `logo.png`, `cursos.csv`, `README.md` y `.nojekyll`.
3. En el repositorio, entra a **Settings → Pages**.
4. En **Source**, elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
5. Espera uno o dos minutos. La página quedará en `https://TU-USUARIO.github.io/cursos-admision/`.

Para compartir un estado directamente, agrega su nombre al final del enlace, por ejemplo `…/cursos-admision/#sinaloa` o `…/#estado-de-mexico`.

## Actualizar cuando salga otro catálogo

Basta con reemplazar `cursos.json` (y `cursos.csv`) por la versión nueva con el mismo formato; la página no necesita cambios.

---
© 2026 El Profe Cota® & Maestros Sinaloa® · #SoyPRONI
