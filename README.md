# Resumidor de Materias Template

Template para organizar apuntes, resúmenes, ejercicios y trabajos prácticos de una carrera, curso o plan de estudio usando Markdown y agentes de IA.

La idea es mantener cada materia ordenada por unidades, separar teoría de ejercicios y documentar los trabajos prácticos en una estructura consistente, fácil de leer en GitHub y compatible con herramientas como Notion.

## Para qué sirve

- Centralizar resúmenes teóricos por unidad.
- Mantener ejercicios y cuestionarios separados de la teoría.
- Documentar trabajos prácticos sin mezclar entregas con apuntes generales.
- Darle reglas claras a un agente de IA para procesar PDFs, transcripciones, notas, consignas y código.
- Crear un repositorio académico reutilizable sin depender de una materia específica.

## Estructura recomendada

```text
.
├── AGENTS.md
├── README.md
├── skills-lock.json
├── .agents/
│   └── skills/
│       ├── agent-browser/
│       │   └── SKILL.md
│       └── pdf-reader/
│           └── SKILL.md
├── docs/
│   └── workflow.md
└── templates/
    └── materia/
        ├── AGENTS.md
        └── unidad-X/
            ├── README.md
            ├── EXERCISES.md
            └── tps/
                └── .gitkeep
```

Cuando uses el template en un repositorio real, copiá `templates/materia` y renombralo con el nombre de la materia:

```text
materia-a/
bibliografia-basica/
laboratorio/
```

## Convenciones principales

- La teoría de cada unidad vive en `./<materia>/<unidad>/README.md`.
- Los ejercicios y cuestionarios viven en `./<materia>/<unidad>/EXERCISES.md`.
- Los trabajos prácticos viven en `./<materia>/<unidad>/tps/<tp>`.
- Cada materia puede tener su propio `AGENTS.md` con objetivos, temario y criterios particulares.
- El `README.md` de una unidad debe explicar conceptos; no debe acumular resoluciones extensas.

## Cómo empezar

1. Usá este repositorio como template en GitHub o clonalo localmente.
2. Copiá `templates/materia` y renombrá la carpeta con el nombre de tu materia.
3. Editá el `AGENTS.md` de la materia con el programa, unidades y criterios reales.
4. Cargá materiales por unidad: PDFs, transcripciones, consignas, notas o enlaces.
5. Generá o completá los `README.md`, `EXERCISES.md` y carpetas de `tps`.

## Publicar en GitHub

Desde la raíz del repo:

```bash
git init
git add .
git commit -m "Initial template"
git branch -M main
git remote add origin https://github.com/<usuario>/<repo>.git
git push -u origin main
```

Luego, en GitHub, podés activar la opción **Template repository** desde `Settings`.

## Qué no incluye

Este template no incluye resúmenes, resoluciones, apuntes reales, transcripciones, PDFs ni contenido académico de una cursada específica. Solo contiene estructura, reglas y documentación base.
