# Image Processor

Guía de inicialización local para clonar este repositorio y ejecutarlo en un equipo nuevo.

## Requisitos

- `git`
- Python `3.11` o superior
- `pip`

## Clonado

1. Clona el repositorio con `git clone <URL_DEL_REPO>`.
2. Ingresa al directorio con `cd image-processor`.

## Entorno virtual

- macOS/Linux: crea el entorno con `python3 -m venv .venv` y actívalo con `source .venv/bin/activate`.
- Windows (PowerShell): crea el entorno con `py -m venv .venv` y actívalo con `.\.venv\Scripts\Activate.ps1`.

## Instalación de dependencias

1. Actualiza pip con `pip install --upgrade pip`.
2. Instala dependencias con `pip install -r requirements.txt`.

## Variables de entorno (opcional)

Si el proyecto lo requiere, crea un archivo `.env` en la raíz con las variables necesarias para tu entorno local.

## Ejecución local

Inicia el servidor con `uvicorn main:app --reload`.

Accesos locales:
- Aplicación: `http://127.0.0.1:8000`
- Documentación interactiva: `http://127.0.0.1:8000/docs`

## Solución de problemas

- Si el arranque falla, verifica que `main.py` exponga `app` y no tenga errores de sintaxis.
- Si PowerShell no permite activar el entorno virtual, habilita la ejecución de scripts según la política de tu sistema.

## Comandos útiles

- Desactivar entorno virtual: `deactivate`.
- Reinstalar entorno y dependencias en macOS/Linux: elimina `.venv`, luego ejecuta `python3 -m venv .venv`, `source .venv/bin/activate` y `pip install -r requirements.txt`.
- Reinstalar entorno y dependencias en Windows (PowerShell): elimina `.venv`, luego ejecuta `py -m venv .venv`, `.\.venv\Scripts\Activate.ps1` y `pip install -r requirements.txt`.
