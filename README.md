# Pre-entrega 4: Extracción y almacenamiento de datos vía API

## 1. Descripción

Este proyecto realiza una petición HTTP `GET` a JSONPlaceholder, una API pública de prueba que no requiere API Key. Recupera publicaciones, conserva los campos `userId`, `id`, `title` y `body`, y guarda el resultado en `data_extracted.json`.

La configuración se lee desde un archivo local `.env` mediante `python-dotenv`. El archivo `.env` no debe subirse a GitHub; el repositorio incluye `.env.example` como plantilla.

## 2. Estructura del repositorio

Todos estos archivos deben estar directamente en la carpeta raíz del repositorio de GitHub (no dentro de otra carpeta adicional):

```text
pre-entrega-4-api/
├── .env.example
├── .gitignore
├── README.md
├── data_extracted.json
├── extract_data.py
└── requirements.txt
```

`data_extracted.json` es el archivo de salida de ejemplo. Al ejecutar el script se crea o actualiza automáticamente.

## 3. Requisitos

- Python 3.10 o superior.
- Conexión a Internet para consultar JSONPlaceholder.

## 4. Instalación en Windows (PowerShell)

Abrir PowerShell en la carpeta raíz del repositorio, donde se encuentra `extract_data.py`, y ejecutar:

```powershell
# Crear un entorno virtual
py -m venv .venv

# Activar el entorno virtual
.\.venv\Scripts\Activate.ps1

# Instalar las dependencias del proyecto
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

# Crear el archivo local de configuración .env
Copy-Item .env.example .env
```

Si el comando `py` no está disponible, usar `python` en su lugar. Si PowerShell bloquea la activación del entorno virtual, se puede ejecutar la instalación y el script usando el ejecutable de `.venv` sin activar el entorno:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe extract_data.py
```

## 5. Configuración

Abrir el archivo `.env` creado en el paso anterior. Sus valores predeterminados son:

```env
API_URL=https://jsonplaceholder.typicode.com/posts
API_LIMIT=10
REQUEST_TIMEOUT=10
OUTPUT_FILE=data_extracted.json
```

JSONPlaceholder no requiere token ni API Key. Las variables de entorno se utilizan para mantener la configuración fuera del código y facilitar futuros cambios.

## 6. Ejecución

Desde la carpeta raíz del proyecto, con el entorno virtual activo, ejecutar:

```powershell
python extract_data.py
```

El programa consulta la API, realiza una transformación básica conservando solo los cuatro campos relevantes y guarda el resultado en `data_extracted.json`.

Una ejecución exitosa debe mostrar un mensaje similar a:

```text
Consultando API: https://jsonplaceholder.typicode.com/posts
Extracción finalizada: 10 registros guardados en ...\data_extracted.json
```

La cantidad exacta depende del valor configurado en `API_LIMIT` y de la respuesta de la API.

## 7. Formato del archivo de salida

El archivo JSON incluye la fuente, la fecha de extracción en UTC, la cantidad de registros y los datos obtenidos:

```json
{
    "source": "https://jsonplaceholder.typicode.com/posts",
    "extracted_at_utc": "fecha y hora de la extracción en UTC",
    "total_records": 10,
    "data": [
        {
            "userId": 1,
            "id": 1,
            "title": "Título de la publicación",
            "body": "Contenido de la publicación"
        }
    ]
}
```

## 8. Manejo de errores

El script contempla errores HTTP mediante `raise_for_status()` y captura respuestas HTTP fallidas (por ejemplo, 404 o 500), tiempos de espera, problemas de conexión, otros errores de petición, respuestas JSON inesperadas, configuraciones inválidas y errores de escritura del archivo. Cuando ocurre un error, informa el motivo y termina con un código de salida distinto de cero.

## 9. Seguridad y buenas prácticas

- No subir `.env` a GitHub.
- No incluir tokens, contraseñas ni claves directamente en el código.
- Mantener `.env.example` sin credenciales reales.
- El archivo `.gitignore` excluye `.env`, entornos virtuales y archivos temporales de Python.

## 10. API utilizada

- Servicio: [JSONPlaceholder](https://jsonplaceholder.typicode.com/)
- Endpoint: `GET https://jsonplaceholder.typicode.com/posts?_limit=10`
