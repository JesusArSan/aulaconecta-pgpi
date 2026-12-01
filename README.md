# AulaConecta | ZAJE Studio

Repositorio de la práctica 9 de Planificación y Gestión de Proyectos Informáticos (Máster Profesional en Ingeniería Informática, UGR, curso 2026/2027).

Simulamos el control de versiones de dos tareas de la entrega 1 de AulaConecta, la agenda accesible para el Colegio de Educación Especial Purísima Concepción. Los ficheros de texto hacen el papel del código.

## Equipo

| Persona | Papel en el proyecto |
|---|---|
| Zakaria Moussammi | Dirección del proyecto, frontend y accesibilidad |
| Jesús Arteaga Santana | Backend, datos y calidad |

## Ramas

| Rama | Para qué sirve | Quién trabaja en ella | Responsable |
|---|---|---|---|
| `main` | Versión estable. Solo entra lo que ya funciona | Los dos, solo mediante merge | Zakaria Moussammi |
| `A9-agenda-dia` | Tarea A9, agenda del día y tareas personales | Zakaria Moussammi y Jesús Arteaga Santana | Zakaria Moussammi |
| `A9-agenda-dia_Zakaria` | Parte de Zakaria en A9 (pantalla de la agenda) | Zakaria Moussammi | Zakaria Moussammi |
| `A9-agenda-dia_Jesus` | Parte de Jesús en A9 (datos de las tareas) | Jesús Arteaga Santana | Jesús Arteaga Santana |
| `A11-reprografia` | Tarea A11, petición y seguimiento de la reprografía | Jesús Arteaga Santana y Zakaria Moussammi | Jesús Arteaga Santana |
| `A11-reprografia_Jesus` | Parte de Jesús en A11 (petición y datos) | Jesús Arteaga Santana | Jesús Arteaga Santana |
| `A11-reprografia_Zakaria` | Parte de Zakaria en A11 (pantalla de seguimiento) | Zakaria Moussammi | Zakaria Moussammi |
| `AULA-1-aviso-reprografia-lista` | Incidencia AULA-1 de Jira | Jesús Arteaga Santana | Jesús Arteaga Santana |

## Forma de trabajar

1. Cada tarea sale de `main` en su propia rama, que crea su responsable.
2. Cada persona trabaja en su rama personal (`<tarea>_<nombre>`) y, al terminar, la une con la rama de la tarea.
3. Cuando la tarea está completa, su responsable la une con `main`.
4. Cada hito del proyecto queda marcado con una etiqueta de versión.
5. Las incidencias se gestionan en Jira (proyecto AULA). Su clave va en el nombre de la rama y en los mensajes de commit.

## Versiones

| Etiqueta | Contenido |
|---|---|
| `v1.0.0` | Tareas A9 (agenda del día) y A11 (reprografía) terminadas |
| `v1.0.1` | Corrección de la incidencia AULA-1 |
