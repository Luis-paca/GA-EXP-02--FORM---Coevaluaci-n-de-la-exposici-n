# GA-EXP-02 - FORM: Coevaluación de Exposiciones

Informe individual de coevaluación de exposiciones para la asignatura **Aplicaciones Distribuidas (ISR-701)** — UTEQ (SPA 2026-2027).

- **Evaluador:** Luis Alberto Paca Pilataza
- **Equipo:** LGG

## Estructura del repositorio

```text
.
├── informe_coevaluacion.tex   # Código fuente LaTeX del informe completo
├── informe_coevaluacion.pdf   # PDF compilado del informe
├── caratula_SGA.tex           # Código fuente LaTeX de la carátula de 1 página para el SGA
├── caratula_SGA.pdf           # PDF de 1 página para subir al SGA
├── hojas_campo/               # Fotografías de las hojas de campo manuscritas por grupo
│   ├── grupo1.jpg
│   ├── grupo2.jpg
│   ├── grupo3.jpg
│   └── grupo4.jpg
└── README.md
```

## Requisitos de compilación

- Distribución LaTeX con `pdflatex` (por ejemplo, MiKTeX o TeX Live) y paquetes estándar (`babel`, `xcolor`, `tabularx`, `amsmath`, `graphicx`, `hyperref`, `xurl`, `lmodern`, `microtype`).

## Instrucciones de compilación

Para generar el informe completo (ejecutar dos veces para resolver las referencias de figuras):

```bash
pdflatex informe_coevaluacion.tex
pdflatex informe_coevaluacion.tex
```

Para generar la carátula de una página para el SGA:

```bash
pdflatex caratula_SGA.tex
```
