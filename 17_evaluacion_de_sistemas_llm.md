# 17. Evaluación de sistemas con LLM

## ¿Por qué evaluar?

Un sistema LLM puede cambiar su comportamiento por cambios en prompts, modelos, corpus, parámetros o código. Evaluar con un conjunto de casos permite detectar regresiones y comparar configuraciones de forma repetible. “Lo probé con algunas preguntas y me gustó” no es una evaluación suficiente para una aplicación importante.

## Crear un conjunto de evaluación

Por cada caso guarda:

- pregunta o entrada;
- respuesta de referencia o criterios de aceptación;
- documentos o fuentes esperadas (si aplica);
- comportamiento que debe evitar;
- categoría y nivel de riesgo;
- versión de datos, prompt y modelo evaluados.

Incluye casos normales, ambiguos, sin respuesta en los documentos, preguntas con términos exactos, preguntas que requieren varias fuentes y casos de permisos. Usa datos que tengas permiso para emplear y protege cualquier dato sensible.

Ejemplo de caso, escrito como datos:

```python
caso = {
    "pregunta": "¿Cuánto tiempo tengo para solicitar el reembolso?",
    "fuentes_esperadas": ["politica-reembolso#plazo"],
    "criterios": [
        "Indica el plazo de la política vigente.",
        "Cita la sección usada.",
        "No inventa excepciones.",
    ],
}
```

## Evaluar por etapas

### 1. Calidad de recuperación

Comprueba si los fragmentos relevantes aparecen entre los resultados recuperados.

- **Recall@k:** proporción de fragmentos relevantes encontrados en los primeros `k` resultados.
- **Precision@k:** proporción de los primeros `k` resultados que son relevantes.
- **MRR:** mide qué tan pronto aparece el primer resultado relevante.

Las métricas necesitan juicios de relevancia razonables; no hay un número universal que signifique “bueno”.

### 2. Calidad de la respuesta

Revisa corrección, cobertura, claridad, seguimiento de instrucciones y citas. Puedes usar revisión humana, reglas automáticas para propiedades sencillas o un LLM evaluador. Un LLM evaluador puede equivocarse y tener sesgos; calibra sus puntuaciones contra revisiones humanas.

### 3. Fidelidad a fuentes

Comprueba si las afirmaciones importantes están respaldadas por los fragmentos citados y si las citas realmente corresponden al documento. Tener citas no garantiza que el texto esté sustentado.

### 4. Seguridad y acceso

Prueba preguntas que intentan revelar documentos de otro usuario, evadir instrucciones, extraer secretos o activar acciones no autorizadas. Evalúa el control de acceso del sistema, no solo la respuesta del modelo.

### 5. Latencia y costo

Registra tiempos por etapa, tokens, llamadas a embeddings y generación, y costo estimado o real. Evalúa percentiles de latencia en un conjunto representativo, no solo un promedio pequeño.

## Comparación simple de conjuntos

Si las respuestas objetivo tienen una forma verificable, prueba reglas deterministas antes de usar otro LLM como juez.

```python
esperada = "30 días"
respuesta = "La política establece un plazo de 30 días."

coincide = esperada.casefold() in respuesta.casefold()
print(coincide)
```

Esta regla sirve para una comprobación sencilla, pero falla con sinónimos, paráfrasis y respuestas correctas con otra formulación.

## Protocolo de evaluación

1. Congela un conjunto de casos representativo y registra su procedencia.
2. Separa datos de desarrollo y prueba; evita ajustar el sistema sobre todos los casos de prueba.
3. Registra versiones de corpus, fragmentación, modelo, prompt y parámetros.
4. Ejecuta la misma evaluación antes y después de un cambio.
5. Analiza errores por etapa y categoría, no solo la puntuación agregada.
6. Revisa manualmente una muestra de resultados, especialmente de alto riesgo.
7. Despliega gradualmente y mantén una forma de volver atrás.

## Tabla de errores útil

| Síntoma | Etapa posible | Qué revisar |
|---|---|---|
| La respuesta cita el documento equivocado | Recuperación | embedding, filtros, chunking, búsqueda híbrida |
| El fragmento correcto aparece, pero la respuesta lo distorsiona | Generación | prompt, orden y cantidad del contexto, formato |
| Respuesta válida para el usuario equivocado | Autorización | filtros de tenant, permisos y cachés |
| Responde cuando falta evidencia | Abstención | instrucción, umbral de recuperación y evaluación de casos sin respuesta |
| P95 de latencia alto | Sistema | embeddings, base de datos, proveedor LLM y llamadas secuenciales |

## Errores comunes

1. **Usar solo unas pocas preguntas fáciles.** Incluye variación, casos límite y preguntas sin respuesta.
2. **Evaluar únicamente la redacción final.** Separa recuperación, generación, seguridad, latencia y costo.
3. **Cambiar los casos cada vez.** Mantén una suite fija y registra su versión.
4. **Optimizar sobre el conjunto de prueba.** Separa desarrollo de prueba para reducir sobreajuste.
5. **Confiar ciegamente en un juez LLM.** Calibra contra personas y permite resultados “no concluyentes”.
6. **Mirar solo una puntuación promedio.** Un promedio alto puede esconder fallos graves de seguridad o de una categoría concreta.

## Ejercicios

1. Diseña diez preguntas para tu corpus, incluyendo dos sin respuesta y dos con restricciones de acceso.
2. Define criterios binarios para exactitud, cita y abstención.
3. Crea una tabla con pregunta, fragmentos recuperados, respuesta, citas, latencia y resultado de revisión.
