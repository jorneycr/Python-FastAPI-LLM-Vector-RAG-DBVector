# 18. Cómo unir RAG con FastAPI

Este módulo conecta la ruta de Python/FastAPI con los temas de LLM. Presenta la arquitectura; el código de proveedores LLM y bases vectoriales queda expresado mediante interfaces para no fingir que todos ofrecen el mismo SDK.

## Arquitectura básica

```text
Cliente HTTP
   ↓ POST /preguntar
FastAPI: valida solicitud y autentica
   ↓
Servicio RAG: aplica permisos y busca evidencia
   ↓
Generador: recibe pregunta + contexto
   ↓
Respuesta JSON con texto y referencias
```

En un proyecto pequeño puedes tener módulos separados para rutas, esquemas, recuperación y generación. La ruta HTTP debe coordinar el flujo, no contener toda la lógica de indexación y búsqueda.

## Esquemas de entrada y salida

```python
from pydantic import BaseModel, Field

class PreguntaEntrada(BaseModel):
    pregunta: str = Field(min_length=1, max_length=2000)

class Referencia(BaseModel):
    documento_id: str
    fragmento_id: str

class RespuestaRAG(BaseModel):
    respuesta: str
    referencias: list[Referencia]
```

En Pydantic, la validación de forma no demuestra que una respuesta sea correcta. Mantén referencias asociadas a documentos recuperados reales, no generadas libremente por el modelo sin verificación.

## Ruta ilustrativa con dependencias abstractas

```python
from fastapi import FastAPI, Depends

app = FastAPI()

# Estas funciones representan servicios que implementarás con tus proveedores.
def obtener_usuario_actual():
    ...

def obtener_servicio_rag():
    ...

@app.post("/preguntar", response_model=RespuestaRAG)
def preguntar(
    solicitud: PreguntaEntrada,
    usuario=Depends(obtener_usuario_actual),
    rag=Depends(obtener_servicio_rag),
):
    return rag.responder(pregunta=solicitud.pregunta, usuario=usuario)
```

Es un ejemplo de estructura, no es ejecutable hasta implementar dependencias, autenticación y el servicio RAG. En particular, `...` no es un mecanismo de autenticación: no expongas un endpoint real con usuario o permisos simulados.

## Separación de responsabilidades

- **Endpoint:** acepta una solicitud validada y devuelve una respuesta HTTP.
- **Servicio RAG:** coordina embedding de consulta, recuperación, preparación de contexto y generación.
- **Repositorio/índice:** consulta documentos y vectores respetando filtros.
- **Cliente LLM:** oculta el SDK específico y trata errores del proveedor.
- **Evaluación:** ejecuta casos de prueba fuera del flujo de cada petición.

## Índice fuera del endpoint

La creación inicial del índice suele ser un proceso separado del endpoint que responde preguntas. Para un corpus actualizado, diseña un proceso de ingesta idempotente que extraiga documentos, genere chunks y embeddings, actualice el índice y registre errores. No vuelvas a indexar todos los documentos por cada petición HTTP.

## Consideraciones de producción

- Define autenticación y autorización antes de recuperar datos.
- No registres secretos, documentos completos ni datos personales sin necesidad.
- Configura timeouts y manejo de errores para cada servicio externo.
- Evita duplicar reintentos si el SDK ya reintenta automáticamente.
- Considera tareas en segundo plano para ingesta larga; responde a la pregunta solo después de completar su recuperación y generación.
- Mantén límites de tamaño y uso para solicitudes.
- Añade pruebas unitarias al servicio, pruebas de integración del índice y evaluaciones de calidad RAG.

## Orden sugerido para construirlo

1. Implementa un endpoint `/health` sin LLM.
2. Crea un esquema de pregunta y valida entradas con Pydantic.
3. Implementa recuperación sobre pocos documentos locales, con permisos definidos.
4. Añade embeddings y una base vectorial, guardando metadata y referencias.
5. Añade una llamada a un proveedor LLM mediante su SDK oficial.
6. Devuelve respuesta y referencias verificadas por tu aplicación.
7. Crea una suite de evaluación y establece una línea base.
8. Añade autenticación, observabilidad, límites y despliegue.

## Errores comunes

1. **Llamar al LLM al importar el módulo o iniciar cada proceso.** Inicializa recursos con el ciclo de vida adecuado y separa configuración de lógica.
2. **Hacer ingesta dentro de cada solicitud de pregunta.** Indexa por un proceso dedicado.
3. **Usar el ID de usuario enviado por el cliente como autorización.** Obtén identidad y permisos de una sesión/token autenticado del servidor.
4. **Devolver fuentes que el modelo inventó.** Verifica IDs contra los resultados recuperados.
5. **No manejar fallos de proveedores.** Una API externa puede fallar, tardar o limitar solicitudes.
6. **No evaluar antes de cambiar el prompt o los chunks.** Compara contra una suite fija para detectar regresiones.
