# Prácticas 3: LLM, embeddings, RAG y evaluación

Esta serie pasa de ejercicios locales sin costo a una integración de proveedor y una API. No pegues documentos privados ni credenciales en herramientas externas. Las llamadas reales a modelos pueden tener costo; comienza con datos públicos y un conjunto pequeño.

## Datos de práctica sugeridos

Crea tres archivos `.txt` cortos escritos por ti, con información pública o inventada para el ejercicio, por ejemplo:

- `politica_devoluciones.txt`;
- `guia_cuenta.txt`;
- `horario_atencion.txt`.

Incluye títulos, secciones y algunas respuestas que puedas verificar literalmente. Evita documentos con datos personales.

---

## Práctica 1 — Diseñar un prompt

Elige una tarea sencilla de extracción, como extraer categoría, prioridad y resumen de un mensaje inventado.

Escribe tres prompts:

1. uno vago;
2. uno con rol y objetivo claros;
3. uno con objetivo, contexto, límites, formato y conducta cuando falten datos.

Usa una tabla para comparar claridad, ambigüedades y posibles fallos. No ejecutes un LLM todavía.

---

## Práctica 2 — Salida estructurada con Pydantic

Define un modelo para extraer un incidente:

- `categoria`: cadena;
- `prioridad`: una opción de un conjunto pequeño;
- `resumen`: cadena con límite razonable;
- `requiere_seguimiento`: booleano.

Prueba datos válidos, campos faltantes, campo extra y valores inválidos. Decide qué modo de configuración del modelo te ayuda a rechazar campos adicionales.

**Observación:** que los datos pasen el esquema no significa que la etiqueta sea correcta. La corrección semántica necesitará evaluación.

---

## Práctica 3 — Similitud vectorial sin modelo

Usa la función de similitud coseno de [embeddings y vectores](14_embeddings_y_vectores.md). Prueba:

- dos vectores idénticos;
- vectores ortogonales;
- vectores opuestos;
- vectores de distintas dimensiones;
- un vector de ceros.

Escribe qué casos producen valores o errores y qué representa —y qué no representa— ese resultado.

---

## Práctica 4 — Preparar documentos y fragmentos

Lee los tres archivos de práctica y crea una estructura como:

```python
fragmento = {
    "id": "devoluciones#plazo-01",
    "texto": "...",
    "documento": "devoluciones",
    "seccion": "plazo",
    "idioma": "es",
}
```

Implementa extracción simple de texto y fragmentación que respete párrafos. Conserva el origen de cada fragmento.

**Pruebas:** documento vacío, párrafo más largo que el límite, varias secciones y texto con saltos de línea.

---

## Práctica 5 — Recuperación léxica de referencia

Antes de embeddings, implementa una búsqueda sencilla por palabras normalizadas sobre tus fragmentos. Devuelve los fragmentos con más coincidencias y muestra sus IDs.

**Propósito:** tener una línea base sencilla para comparar con búsqueda semántica. Esta búsqueda no comprende sinónimos.

**Casos:** consulta con frase exacta, sinónimos, código o nombre específico, y pregunta sin resultado.

---

## Práctica 6 — Generar y guardar embeddings

Elige un modelo/proveedor solo cuando llegues a esta etapa. Lee la documentación del SDK oficial vigente para Python y del modelo de embeddings elegido; no asumas que el SDK de un LLM también genera embeddings.

Implementa una función que:

1. reciba texto;
2. llame al servicio de embeddings;
3. compruebe dimensión y resultado;
4. guarde vector, ID, modelo y metadata;
5. no registre la clave ni el texto sensible.

Primero haz una prueba pequeña con dos o tres textos no sensibles. Separa los secretos de los archivos `.py` y `.md`.

---

## Práctica 7 — Búsqueda vectorial en memoria

Guarda los embeddings de fragmentos en una lista y calcula la similitud contra el embedding de consulta. Devuelve los primeros `k` resultados con puntuación y metadata.

**Comprueba:**

- todos los vectores tienen la misma dimensión;
- el orden de resultados es descendente por similitud;
- `k` no supera el número de documentos;
- una consulta sin evidencia no genera referencias falsas.

Esta práctica es una línea base pequeña, no una solución eficiente de producción.

---

## Práctica 8 — Persistencia e índice vectorial

Escoge un almacenamiento para el ejercicio. Comienza local si basta; si usas una base vectorial, aprende primero operaciones de insertar, actualizar, buscar y eliminar.

Guarda al menos:

- ID estable del fragmento;
- texto o referencia al texto;
- vector;
- origen y sección;
- modelo y versión de indexación;
- campos necesarios para permisos.

**Prueba crítica:** crea dos tenants ficticios y demuestra que la consulta de uno no recupera fragmentos del otro. El filtro debe aplicarse desde el servidor, no aceptar sin validar el tenant indicado por el cliente.

---

## Práctica 9 — Construir un RAG mínimo

Implementa el flujo en una función independiente de FastAPI:

1. recibe pregunta y contexto de usuario;
2. crea embedding de consulta;
3. recupera candidatos aplicando permisos;
4. arma el contexto con límite de longitud;
5. genera una respuesta usando los fragmentos;
6. devuelve respuesta y referencias verificadas desde resultados reales.

Incluye una instrucción de abstención cuando la evidencia sea insuficiente. No confíes en una instrucción de prompt como control de permisos.

**Pruebas:** respuesta conocida, consulta no cubierta por documentos, fragmento irrelevante, consulta con término exacto y usuario sin permiso.

---

## Práctica 10 — Evaluar recuperación

Prepara al menos diez preguntas con fragmentos relevantes identificados manualmente. Para cada pregunta, guarda los primeros `k` IDs recuperados.

Calcula `Recall@k` y `Precision@k` de manera local para esta colección pequeña. Compara:

- fragmentación por párrafos;
- dos valores distintos de `k`;
- búsqueda léxica;
- búsqueda vectorial;
- opcionalmente, combinación de resultados.

No elijas la configuración solo porque una pregunta de ejemplo se ve bien; analiza errores por categoría.

---

## Práctica 11 — Evaluar respuestas y citas

Crea una rúbrica por respuesta:

- responde correctamente según fuente;
- cita la fuente correcta;
- no agrega afirmaciones sin soporte;
- se abstiene cuando no hay evidencia;
- cumple formato esperado.

Usa primero evaluación manual y reglas deterministas para propiedades simples. Si pruebas un LLM como juez, compara una muestra de sus puntuaciones con revisión humana.

---

## Práctica 12 — RAG con FastAPI

Conecta el servicio RAG con un endpoint `POST /preguntar`:

- modelo Pydantic de entrada con límite de pregunta;
- modelo de salida con texto y referencias;
- identidad y permisos obtenidos de autenticación del servidor;
- lógica RAG en un servicio separado;
- errores del proveedor convertidos a respuestas HTTP adecuadas sin exponer secretos;
- pruebas de endpoint y servicio.

**Importante:** no marques autenticación como terminada si estás usando un usuario fijo de prueba.

---

## Mini proyecto — Asistente de documentación

Construye un asistente que responde únicamente con base en tus documentos de práctica y muestra referencias.

### Entregables

- proceso reproducible de ingesta;
- fragmentos con metadata y origen;
- embeddings y almacenamiento seleccionados;
- endpoint FastAPI;
- respuestas con referencias comprobables;
- evaluación con preguntas respondibles y no respondibles;
- registro de configuración/modelo usada;
- nota sobre límites, costo, latencia y privacidad.

### Criterios de aceptación

- No expone datos de otro tenant en tus pruebas.
- Las referencias devueltas pertenecen a resultados realmente recuperados.
- En casos sin evidencia, el sistema no inventa una fuente.
- Se puede reconstruir el índice desde los archivos de origen.
- Los resultados de evaluación se guardan para comparar cambios.
