# SinTenedor Backend 🍔

Backend de **SinTenedor**, la dark kitchen de comidas rápidas. Construido con **Python** y **Flask** como proyecto de aprendizaje guiado: cada línea se entiende antes de escribirse.

> 🚧 **Estado**: en desarrollo activo — Fase 0 (Setup).

## Stack

| Herramienta | Rol |
|-------------|-----|
| Python 3.14 | Lenguaje |
| Flask | Micro framework web |
| venv + pip | Entorno y dependencias |

## Quick start

```bash
# 1. Creá y activá el entorno virtual
python3 -m venv .venv
source .venv/bin/activate

# 2. Instalá las dependencias
pip install flask

# 3. Corré la app
python app.py
```

## Estructura del proyecto

```
comidas-rapidas/
├── app.py               # Punto de entrada de la app
├── CONSTITUCION.md      # Reglas de gobierno del proyecto
├── PLAN-DE-ESTUDIO.md   # Mapa de conceptos (Python → Flask → persistencia)
├── PLAN-DE-EJECUCION.md # Roadmap de fases
└── .venv/               # Entorno virtual (no se versiona)
```

## Roadmap

| Fase | Objetivo |
|------|----------|
| 0 | Setup: entorno, venv, "Hola mundo" |
| 1 | Menú estático en Python puro |
| 2 | Menú en la web (Flask + templates) |
| 3 | Carrito (sesiones) |
| 4 | Hacer el pedido (POST) |
| 5 | Persistencia (SQLite) |
| 6 | Panel admin (CRUD) |
| 7 | Pulido (CSS, validaciones) |

## Cómo trabajamos

Este proyecto sigue una **constitución** de aprendizaje (ver `CONSTITUCION.md`): concepto antes que código, verificación antes de avanzar, y el código lo escribe quien está aprendiendo. El objetivo no es "terminar rápido", es **entender**.

## Próximo paso

Avanzar en la Fase 0 y ver "Hola mundo" corriendo en el navegador.
