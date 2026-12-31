# Plataforma de seguimiento académico — Secundaria “Niños Héroes”

Aplicación web de una sola página para consultar y registrar información académica de una escuela secundaria **ficticia**: alumnos, estrategias pedagógicas, evaluación por competencias, plan de estudios y formación docente.

**Equipo:** Rosamaría Sánchez Sánchez
**Última actualización:** diciembre de 2026

## URL pública

**https://mv54509-hub.github.io/Ni-os-heroes/**

La página funciona en computadora y en celular. Al abrirla muestra datos de ejemplo; para ver y editar los datos reales de la hoja de cálculo hay que escribir la clave en la franja superior y pulsar **Conectar**.

## ¿Qué es la plataforma?

Es un tablero escolar que toma sus datos de una hoja de cálculo de Google y los presenta en seis secciones con búsqueda, filtros y gráficas. Tiene tres piezas:

1. **Hoja de cálculo de Google**: guarda los datos en pestañas (alumnos, estrategias, evaluación, plan de estudios y cursos).
2. **Script de Google Apps Script (`Code.gs`)**: convierte la hoja en una aplicación web que entrega cada tabla en formato JSON y permite agregar o editar filas con una clave.
3. **Página `index.html`**: la interfaz que ve la persona usuaria, publicada con GitHub Pages.

> Todos los datos son inventados con fines de práctica. Las competencias, asignaturas, indicadores y cursos no corresponden a ningún plan de estudios oficial.

## Módulos

| Módulo | Qué hace |
|---|---|
| **Inicio** | Menú con las cinco secciones, el número de registros de cada una y la franja de conexión con la hoja. |
| **Alumnos** | Lista de 40 alumnos con su desempeño (Bajo, Medio o Alto) en cinco competencias, su necesidad de atención y su adaptación curricular. Permite buscar por ID, grupo o texto, filtrar por grupo y por necesidad de atención, ordenar columnas y abrir el detalle de cada adaptación. |
| **Estrategias** | 30 estrategias pedagógicas con propósito, competencia, tipo de actividad, agrupación, recursos y criterio de evaluación. Se pueden filtrar por competencia y por tipo de actividad. |
| **Evaluación** | Tablero de barras con la distribución de niveles de cada indicador (11 indicadores), con filtro por alumno. Incluye un formulario para capturar resultados, la tabla de resultados (440 en la hoja de ejemplo), la descarga en CSV y la rúbrica de 4 niveles (Inicial, En desarrollo, Logrado y Destacado). |
| **Plan de estudios** | Competencias, asignaturas con sus horas semanales (30 en total) y la matriz competencia × asignatura, con colores: **P** indica contribución principal y **A** indica contribución de apoyo. |
| **Formación docente** | Tres cursos para docentes, cada uno ligado a una competencia, a sus asignaturas y a sus estrategias, con objetivo, contenidos, evidencia final y el número de alumnos con desempeño Bajo en esa competencia. |

## Cómo se conectan

### Arquitectura

```mermaid
flowchart LR
    A[Hoja de cálculo de Google<br/>8 tablas en 5 pestañas] -->|lee y escribe| B[Apps Script<br/>Code.gs · aplicación web]
    B -->|JSON| C[index.html<br/>GitHub Pages]
    C -->|GET: leer · POST: agregar o editar| B
    C --> D[Navegador<br/>computadora o celular]
```

- La página consulta la URL de la aplicación web con la clave y recibe todas las tablas en JSON (`GET`).
- Al guardar un resultado en **Evaluación**, la página envía una petición `POST` con la acción `guardar`, y el script edita la fila si existe o la agrega si no.
- Si no hay conexión o la clave es incorrecta, la página sigue mostrando los datos de ejemplo que lleva incorporados.

### Relaciones entre los datos

Los módulos se relacionan por identificadores que se repiten en todas las tablas.

```mermaid
erDiagram
    COMPETENCIAS ||--o{ ESTRATEGIAS : "ID_COMPETENCIA"
    COMPETENCIAS ||--o{ INDICADORES : "ID_COMPETENCIA"
    ASIGNATURAS  ||--o{ INDICADORES : "ID_ASIGNATURA"
    ALUMNOS      ||--o{ RESULTADOS  : "ID_ALUMNO"
    INDICADORES  ||--o{ RESULTADOS  : "ID_INDICADOR"
    COMPETENCIAS ||--o{ CURSOS      : "ID_COMPETENCIA"
    ASIGNATURAS  ||--o{ MATRIZ      : "ID_ASIGNATURA"
    COMPETENCIAS ||--o{ MATRIZ      : "columnas C01 a C05"
```

| Identificador | Formato | Dónde se usa |
|---|---|---|
| `ID_ALUMNO` | `ALU-001` | Alumnos, Resultados de evaluación |
| `ID_COMPETENCIA` | `C01` a `C05` | Competencias, Estrategias, Indicadores, Matriz, Cursos; en Alumnos, cada competencia es una columna de desempeño |
| `ID_ASIGNATURA` | `ASG-01` a `ASG-10` | Asignaturas, Indicadores, Matriz, Cursos |
| `ID_INDICADOR` | `I01` a `I11` | Indicadores, Resultados |
| `ID_ESTRATEGIA` | `EST-01` a `EST-30` | Estrategias, Cursos |
| `ID_CURSO` | `CUR-01` a `CUR-03` | Cursos |

### Tablas que entrega el script

| Tabla | Pestaña | Agregar filas por la API |
|---|---|---|
| ALUMNOS | ALUMNOS | Sí |
| ESTRATEGIAS | ESTRATEGIAS | Sí |
| INDICADORES | EVALUACION | No (solo editar) |
| RESULTADOS | EVALUACION | Sí |
| COMPETENCIAS | PLAN_ESTUDIOS | No (solo editar) |
| ASIGNATURAS | PLAN_ESTUDIOS | No (solo editar) |
| MATRIZ | PLAN_ESTUDIOS | No (solo editar) |
| CURSOS | CURSOS | Sí |

Las tablas que están en medio de una pestaña no admiten filas nuevas por la API, porque las fórmulas de resumen no incluirían la fila agregada. Las columnas con fórmula nunca se sobrescriben.

### Reglas de los datos de ejemplo

- **Necesidad de atención:** depende de cuántas competencias tiene el alumno en nivel Bajo: ninguna = *Sin necesidad*, una = *Seguimiento*, dos = *Atención focalizada*, tres o más = *Atención prioritaria*.
- **Adaptación curricular:** cada competencia en nivel Bajo recibe su propia adaptación; con tres o más se agrega una adecuación con reducción de contenidos.
- **Niveles de evaluación:** respetan el desempeño del alumno: Bajo = nivel 1 o 2, Medio = nivel 2 a 4, Alto = nivel 3 o 4.

## Estructura del repositorio

```text
├── index.html   # La aplicación completa (HTML, CSS y JavaScript en un solo archivo)
└── README.md    # Este documento
```

`Code.gs` y el libro de Excel **no** se suben al repositorio, porque `Code.gs` contiene la clave de acceso.

## Publicación

1. **Hoja de cálculo:** se guarda el libro como hoja de Google, con las pestañas ALUMNOS, ESTRATEGIAS, EVALUACION, PLAN_ESTUDIOS, CURSOS y NOTAS.
2. **Script:** en *Extensiones > Apps Script* se pega `Code.gs`, se cambia la constante `CLAVE` y se publica con *Implementar > Nueva implementación > Aplicación web* (ejecutar como el propietario; acceso: cualquier persona). Cada cambio al código requiere publicar una versión nueva, que conserva la misma URL (Google, s. f.).
3. **Página:** se sube `index.html` a un repositorio público y en *Settings > Pages* se elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`. En la cuenta gratuita, GitHub Pages solo está disponible para repositorios públicos (GitHub, s. f.).
4. **Actualizaciones:** se sube de nuevo `index.html` con el mismo nombre desde *Add file > Upload files* y se espera a que termine la publicación en la pestaña *Actions*.

## Seguridad y privacidad

- La **clave no está en el repositorio**: la persona la escribe al abrir la página y queda guardada solo en el navegador de ese dispositivo.
- Con acceso “cualquier persona”, quien tenga la URL del script y la clave puede leer y escribir. Por eso este proyecto usa **únicamente datos ficticios**. Con datos reales de estudiantes habría que restringir el acceso a cuentas de la institución.
- Los repositorios públicos pueden ser vistos por cualquier persona; no se deben subir contraseñas, claves ni datos personales.

## Diseño y accesibilidad

La interfaz se adapta a pantallas de celular: las tablas se desplazan de lado dentro de su recuadro, el texto no baja de 14 px en pantallas pequeñas y los botones y campos miden al menos 44 px de alto. Esto supera el tamaño mínimo de 24 × 24 píxeles que pide el criterio 2.5.8 de las Pautas de Accesibilidad para el Contenido Web (WCAG) 2.2 (World Wide Web Consortium [W3C], 2024).

## Limitaciones y próximos pasos

- Los formularios de la página solo permiten **capturar resultados de evaluación**. Dar de alta o editar alumnos, estrategias y cursos se hace directamente en la hoja de cálculo.
- No hay opción de borrar filas por la aplicación web.
- Un siguiente paso sería agregar formularios de alta y edición para alumnos y estrategias, y un control de acceso por cuenta institucional.

## Fuentes

GitHub. (s. f.). *Quickstart for GitHub Pages*. GitHub Docs. Recuperado el 30 de diciembre de 2026 de https://docs.github.com/en/pages/quickstart

Google. (s. f.). *Web apps*. Google for Developers. Recuperado el 30 de diciembre de 2026 de https://developers.google.com/apps-script/guides/web

World Wide Web Consortium. (2024). *Web content accessibility guidelines (WCAG) 2.2* (Recomendación del W3C del 12 de diciembre de 2024). https://www.w3.org/TR/WCAG22/
