# Workflow de Uso

Este documento resume el flujo recomendado para usar el template con materiales academicos.

## 1. Crear una materia

Copiar la carpeta `templates/materia` y renombrarla:

```text
templates/materia -> materia-a
```

Editar `materia-a/AGENTS.md` con:

- Nombre de la materia.
- Objetivos generales.
- Unidades del programa.
- Criterios de evaluacion.
- Trabajos practicos previstos.

## 2. Crear una unidad

Duplicar `unidad-X` y renombrarla:

```text
unidad-X -> unidad-1_introduccion
```

Completar:

- `README.md` para teoria.
- `EXERCISES.md` para ejercicios.
- `tps/` para trabajos practicos.

## 3. Procesar material teorico

Antes de generar contenido:

1. Leer el `AGENTS.md` de la materia.
2. Identificar si el material viene por actividad, clase o tema.
3. Crear secciones coherentes.
4. Mantener referencias a recursos, imagenes, videos o PDFs.

## 4. Procesar ejercicios

Guardar consignas, cuestionarios y resoluciones extensas en `EXERCISES.md`.

El `README.md` puede incluir un enlace breve:

```markdown
## Ejercicios

Ver [EXERCISES.md](./EXERCISES.md).
```

## 5. Procesar trabajos practicos

Crear una carpeta por TP:

```text
unidad-1_introduccion/
└── tps/
    └── tp1_nombre/
        ├── README.md
        └── src/
```

La documentacion del TP debe incluir:

- Objetivo.
- Consigna.
- Requerimientos.
- Desarrollo.
- Decisiones tecnicas.
- Evidencia o pruebas, si aplica.
