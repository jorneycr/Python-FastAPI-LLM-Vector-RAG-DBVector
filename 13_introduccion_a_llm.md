# 13. Introducción a los LLM

## ¿Qué es un LLM?

Un modelo grande de lenguaje (LLM, *Large Language Model*) es un modelo entrenado para procesar y generar texto. Recibe una entrada —instrucciones, contexto y una pregunta— y produce una salida. No es una base de datos ni garantiza que cada respuesta sea verdadera: puede generar información incorrecta con tono convincente.

## Conceptos básicos

- **Token:** unidad de texto que procesa el modelo. No equivale siempre a una palabra.
- **Prompt:** instrucciones y datos enviados al modelo.
- **Contexto:** información disponible para el modelo en una solicitud.
- **Inferencia:** uso del modelo ya entrenado para generar una respuesta.
- **Temperatura:** parámetro que algunos proveedores ofrecen para variar la selección de tokens. Para salidas repetibles en tareas delicadas se suelen preferir valores bajos; no convierte una respuesta en correcta.
- **Ventana de contexto:** límite de entrada y salida que puede considerar el modelo en una solicitud.
- **Alucinación:** respuesta fabricada, incompleta o no sustentada.

## Una llamada conceptual a un LLM

La interfaz de cada proveedor es diferente. Este ejemplo muestra el patrón —preparar mensajes, llamar al modelo, leer la respuesta— usando pseudocódigo, no una API ejecutable:

```python
# Pseudocódigo: cada proveedor tiene su propio SDK y métodos.
respuesta = cliente_llm.generar(
    instrucciones="Responde con claridad y no inventes datos.",
    entrada="Explica qué es una API en una frase.",
)
print(respuesta.texto)
```

Antes de usar un proveedor real, revisa su SDK y su documentación vigente. No pongas claves API en el código ni en un repositorio; usa variables de entorno o un gestor de secretos.

## Un prompt mejor definido

Una instrucción útil suele especificar objetivo, audiencia, contexto, límites y formato esperado.

```text
Objetivo: resumir el texto proporcionado.
Audiencia: persona que empieza a programar.
Límites: usa solo la información del texto; indica si falta información.
Formato: 3 viñetas, cada una con máximo 20 palabras.
Texto: ...
```

Un prompt claro puede reducir ambigüedad, pero no reemplaza validación ni evaluación.

## Salidas estructuradas

Si tu programa necesita campos concretos, pedir “devuelve JSON” en el texto no basta para garantizar JSON válido. Una aplicación robusta usa el modo de salida estructurada o llamadas a herramientas si el proveedor los soporta, valida la respuesta con un esquema y trata los errores.

Ejemplo didáctico de validación de una salida ya decodificada:

```python
from pydantic import BaseModel, Field

class Etiqueta(BaseModel):
    categoria: str
    confianza: float = Field(ge=0, le=1)

salida_del_modelo = {"categoria": "consulta", "confianza": 0.93}
etiqueta = Etiqueta.model_validate(salida_del_modelo)
print(etiqueta.categoria)
```

La validación confirma forma y restricciones declaradas, no que la clasificación sea semánticamente correcta. Trata la salida del LLM como entrada externa: puede estar incompleta o equivocada.

## Cuándo no necesitas un LLM

Si la tarea se resuelve con reglas claras, una consulta SQL o una función normal, esa solución suele ser más rápida, barata y predecible. Usa un LLM cuando aporta comprensión o generación de lenguaje que no se puede manejar bien con reglas simples.

## Errores comunes

1. **Creer que el modelo consulta automáticamente tus datos privados.** Solo conoce lo incluido en el contexto o disponible mediante herramientas conectadas.
2. **Tratar una respuesta fluida como prueba de verdad.** Comprueba hechos y fuentes según el riesgo de la aplicación.
3. **Pedir JSON y asumir que siempre será válido.** Usa salidas estructuradas y valida también del lado de tu aplicación.
4. **Exponer secretos o datos sensibles en prompts y logs.** Minimiza y protege lo que envías y guardas.
5. **Usar un LLM para lógica determinista.** Prefiere código normal para validaciones y cálculos exactos.

## Ejercicios

1. Redacta dos prompts para resumir el mismo texto: uno ambiguo y otro con objetivo, audiencia, límites y formato.
2. Diseña un esquema para una extracción de evento con `fecha`, `lugar` y `descripcion`.
3. Anota tres maneras en que una respuesta podría estar bien formada, pero ser incorrecta.
