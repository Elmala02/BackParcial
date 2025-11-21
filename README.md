# Product Catalog API (ParcialBack)

Proyecto backend mínimo construido con FastAPI para administrar vendedores y productos. Incluye autenticación por token (OAuth2 / JWT), operaciones CRUD para productos y generación de descripciones e imágenes de producto (a través de funciones que actúan como marcadores de posición para Gemini / Pollinations).

## Estructura principal

- `main.py`: Punto de entrada de la API. Registra rutas para registro de vendedores, obtención de token, y rutas protegidas para CRUD de productos. Inicializa la base de datos (borra y crea tablas al inicio) y configura CORS.
- `models.py`: Modelos de SQLAlchemy (`Vendedor`, `Producto`).
- `crud.py`: Operaciones de base de datos (crear vendedor, obtener vendedor por email, crear/leer/actualizar/eliminar productos).
- `database.py`: Configuración de SQLAlchemy y creación de `SessionLocal` y `engine`. Lee `DATABASE_URL` desde variables de entorno.
- `schemas.py`: Modelos Pydantic (vendedores, tokens y productos) usados como esquemas de entrada/salida.
- `security.py`: Hashing de contraseñas con `passlib` y manejo de JWT (crear/decodificar tokens). Lee `SECRET_KEY` desde variables de entorno.
- `gemini_client.py`: Funciones placeholder para generar descripciones de marketing e imágenes. Usa `GEMINI_API_KEY` si está disponible pero no realiza llamadas reales por ahora.
- `frontend/`: Archivos estáticos de ejemplo (HTML, CSS, JS) posiblemente usados para consumir la API desde el navegador.

## Características

- Registro de vendedores (email + password).
- Login con OAuth2 (form-data) que devuelve un JWT.
- Rutas protegidas para listar, crear, actualizar y eliminar productos. Las rutas verifican el token y asocian productos con el `vendedor_email`.
- Al crear un producto, el backend genera una descripción de marketing y una URL de imagen con funciones placeholder (`gemini_client.py`).

## Requisitos

- Python 3.11+ (adaptar según tu entorno)
- Dependencias listadas en `requirements.txt` (FastAPI, SQLAlchemy, pydantic v2, uvicorn, python-jose, passlib, python-dotenv, psycopg2-binary, etc.)

## Variables de entorno importantes

- `DATABASE_URL`: URL de la base de datos (ej. `postgresql://user:password@localhost/dbname`).
- `SECRET_KEY`: clave secreta usada para firmar JWT.
- `GEMINI_API_KEY`: (opcional) API key para integración con Gemini si se implementa.
- `FRONTEND_URL`: URL del frontend permitida por CORS (opcional).

## Cómo ejecutar (local)

1. Crear un entorno virtual e instalar dependencias:

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1; pip install -r requirements.txt
```

2. Crear un archivo `.env` con las variables mencionadas, por ejemplo:

```
DATABASE_URL=postgresql://user:password@localhost/dbname
SECRET_KEY=tu_clave_secreta_aqui
GEMINI_API_KEY=
FRONTEND_URL=http://localhost:8000
```

3. Ejecutar la aplicación:

```powershell
uvicorn main:app --reload
```

Nota: `main.py` en su inicio borra y recrea las tablas (llama a `Base.metadata.drop_all` y `create_all`). Ten cuidado al ejecutar en un entorno con datos reales.

## Observaciones y posibles mejoras

- `gemini_client.py` contiene implementaciones de marcador de posición. Reemplazar con llamadas reales a la API de Gemini (o cualquier servicio de generación) y manejar errores/latencia.
- Evitar recrear/borar tablas en `main.py` en producción; usar migraciones con Alembic y ejecutar creación de tablas sólo cuando sea necesario.
- Añadir validaciones y permisos más estrictos (por ejemplo, solo permitir modificar/eliminar productos al vendedor dueño del producto).
- Añadir pruebas unitarias y CI.

## Licencia

Proyecto entregado como ejercicio. Añadir la licencia que corresponda si vas a publicarlo.

---

Si quieres, puedo:
- Inicializar un repositorio git local y hacer el commit inicial (puedo hacerlo ahora). 
- Añadir un remoto y hacer push (necesitaré la URL del repo remoto y permisos configurados en tu máquina).
