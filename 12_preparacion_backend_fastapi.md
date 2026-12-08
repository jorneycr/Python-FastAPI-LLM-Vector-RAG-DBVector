# 12. Preparación para backend y FastAPI

El objetivo de esta ruta es aprender Python con bases sólidas y luego construir APIs web con FastAPI. No es necesario dominar cada rincón del lenguaje antes de empezar, pero sí conviene comprender los conceptos de esta lista.

## Conocimientos de Python que usarás

- Variables, tipos, cadenas, colecciones y condiciones.
- Ciclos y comprensión de listas.
- Funciones, parámetros, valores de retorno y anotaciones de tipos.
- Diccionarios y estructuras anidadas para representar datos.
- Excepciones y lectura de errores.
- Módulos e imports para dividir el programa en archivos.
- Clases y `dataclass` cuando un modelo de dominio lo justifique.

## Módulos e imports

Un módulo suele ser un archivo Python. Puedes importar módulos de la biblioteca estándar o código de otro archivo del proyecto.

```python
from pathlib import Path

ruta = Path("datos") / "usuarios.json"
print(ruta)
```

Evita nombres de archivo que oculten módulos estándar o instalados, por ejemplo `json.py`, `typing.py` o `fastapi.py`: pueden hacer que un import cargue el archivo equivocado.

## Entornos virtuales y paquetes

Un entorno virtual mantiene las dependencias de un proyecto separadas de otros proyectos. Desde la carpeta del proyecto:

```bash
python -m venv .venv
```

Activación en Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Activación en Git Bash:

```bash
source .venv/Scripts/activate
```

Instala paquetes dentro del entorno virtual. Para comprobar qué intérprete estás usando:

```bash
python --version
python -m pip --version
```

No compartas ni subas la carpeta `.venv` al control de versiones; normalmente se incluye en `.gitignore`.

## Bases web importantes

Antes o mientras aprendes FastAPI, familiarízate con estas ideas:

- **HTTP**: comunicación mediante solicitudes y respuestas.
- **Métodos**: `GET` suele consultar, `POST` suele crear, `PUT` reemplaza, `PATCH` modifica parcialmente y `DELETE` elimina.
- **Rutas**: una ruta como `/usuarios/42` identifica un recurso.
- **Códigos de estado**: por ejemplo, `200` para éxito, `201` para creación, `404` para no encontrado y `422` para datos no válidos.
- **JSON**: formato común para enviar objetos y listas.
- **Cliente y servidor**: el cliente envía una solicitud; el servidor procesa y responde.

Estos usos son convenciones habituales de APIs HTTP, no sustituyen el diseño específico de cada API.

## Ejemplo de JSON en Python

```python
import json

usuario = {"id": 1, "nombre": "Rita", "activo": True}
texto_json = json.dumps(usuario, ensure_ascii=False)
print(texto_json)

usuario_decodificado = json.loads(texto_json)
print(usuario_decodificado["nombre"])
```

`json.dumps()` convierte un valor de Python a texto JSON y `json.loads()` hace la operación inversa para una cadena JSON. Para archivos existe `json.dump()`/`json.load()`; maneja los errores esperables de lectura y contenido.

## Hacia tu primera aplicación FastAPI

Cuando tengas las bases, instala FastAPI y un servidor ASGI dentro del entorno virtual con el comando recomendado por la documentación vigente de FastAPI. Un ejemplo mínimo del tipo de código que aprenderás es:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def inicio():
    return {"mensaje": "Hola, API"}
```

En una aplicación real aprenderás a iniciar un servidor ASGI, declarar rutas y parámetros, validar cuerpos de solicitud con modelos, responder con códigos apropiados y separar la lógica del endpoint.

## Ruta recomendada después de estos fundamentos

1. Completa los ejercicios y el proyecto integrador.
2. Aprende módulos, imports y cómo estructurar un proyecto pequeño.
3. Practica lectura/escritura de archivos y manejo de excepciones.
4. Entiende HTTP, JSON y métodos/códigos de estado.
5. Empieza FastAPI con una API pequeña de tareas o contactos.
6. Añade pruebas, persistencia con una base de datos y configuración segura.

## Errores comunes al comenzar con APIs

1. **Pensar que `input()` recibe datos de una petición web.** En una API, FastAPI analiza la solicitud HTTP.
2. **Devolver cadenas JSON construidas a mano.** Devuelve diccionarios/listas compatibles y deja que el framework serialice; evita concatenar JSON manualmente.
3. **Poner toda la aplicación en un único endpoint.** Separa validación, lógica y acceso a datos a medida que crezca el proyecto.
4. **Guardar secretos directamente en el código.** Usa configuración fuera del código y nunca publiques credenciales.
5. **Asumir que una API está protegida porque tiene una URL difícil de adivinar.** La autenticación y autorización requieren mecanismos explícitos.
6. **Instalar dependencias fuera del entorno virtual por accidente.** Comprueba qué intérprete y `pip` estás usando.
