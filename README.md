# Ruta de aprendizaje: Python, FastAPI y sistemas LLM/RAG

Este repositorio de apuntes está organizado para llevarte desde los fundamentos de Python hasta el diseño de una aplicación de preguntas y respuestas con RAG, expuesta mediante una API. Cada tema tiene una nota teórica; los cuadernos de prácticas permiten aplicar lo aprendido gradualmente.

## Objetivo final

Al terminar la ruta podrás construir una aplicación que:

1. recibe documentos y los transforma en fragmentos con metadata;
2. crea embeddings y los almacena para búsqueda semántica;
3. recupera fragmentos pertinentes respetando permisos;
4. entrega evidencia y una pregunta a un LLM;
5. devuelve respuestas y referencias mediante FastAPI;
6. evalúa recuperación, calidad de respuesta, seguridad, latencia y costo.

No es necesario usar un proveedor o base de datos vectorial específica al inicio. Primero aprende los conceptos y crea una línea base pequeña; después elige herramientas según tus requisitos de idioma, privacidad, volumen, costo y operación.

## Cómo estudiar

Para cada bloque:

1. Lee la nota teórica correspondiente.
2. Ejecuta los ejemplos y predice qué harán antes de correrlos.
3. Resuelve las prácticas sin copiar una solución completa.
4. Prueba tanto el caso normal como entradas límite y erróneas.
5. Guarda tus programas `.py` en una carpeta propia, separada de estas notas.
6. Anota qué errores encontraste y cómo los diagnosticastes.
7. Avanza cuando puedas explicar el código con tus palabras y modificarlo sin romperlo.

Los fragmentos que contienen nombres como `cliente_llm.generar()` o `indice.buscar()` están marcados como pseudocódigo cuando dependen de un proveedor o producto concreto. No los ejecutes tal cual: reemplázalos por la interfaz documentada del SDK o servicio elegido.

## Requisitos recomendados

- Python 3.10 o posterior.
- Una terminal y un editor de código.
- Un entorno virtual por proyecto cuando empieces a instalar dependencias.
- Para las primeras prácticas, solo Python y su biblioteca estándar.
- Más adelante, FastAPI, Pydantic, un SDK de proveedor LLM y una opción de almacenamiento elegida conscientemente.

No incluyas claves API, contraseñas, datos personales ni documentos confidenciales en estos apuntes, en el código fuente o en repositorios públicos. Las llamadas a servicios externos pueden tener costo; comienza con pocas entradas de prueba y revisa el precio y la política de datos del proveedor.

## Ruta completa

### Etapa 1 — Fundamentos de Python

Aprende sintaxis y las herramientas básicas del lenguaje antes de añadir frameworks.

| Tema | Nota teórica |
|---|---|
| Variables, tipos, conversiones y mutabilidad | [01_variables_y_tipos.md](01_variables_y_tipos.md) |
| Cadenas, slicing, métodos y Unicode | [02_cadenas.md](02_cadenas.md) |
| Entrada/salida, formato y validación | [03_entrada_y_salida.md](03_entrada_y_salida.md) |
| Operadores, comparación y cortocircuito | [04_operadores.md](04_operadores.md) |
| Condiciones, truthiness y `match` | [05_condicionales.md](05_condicionales.md) |
| Ciclos, `while not`, centinelas y `for...else` | [06_ciclos.md](06_ciclos.md) |
| Listas, tuplas, conjuntos, diccionarios y copias | [07_colecciones.md](07_colecciones.md) |
| Funciones, argumentos, alcance y anotaciones | [08_funciones.md](08_funciones.md) |
| Clases, objetos, atributos y dataclasses | [09_clases_y_objetos.md](09_clases_y_objetos.md) |
| POO, composición, herencia, protocolos y excepciones | [10_poo.md](10_poo.md) |

**Práctica en paralelo:** [PRACTICAS_01_fundamentos_python.md](PRACTICAS_01_fundamentos_python.md).

### Etapa 2 — Proyecto Python y backend

Antes de crear una aplicación web, practica cómo separar código, validar datos, persistir información y probar el comportamiento.

| Tema | Material |
|---|---|
| Agenda de contactos como primer proyecto | [11_proyecto_integrador.md](11_proyecto_integrador.md) |
| Módulos, JSON, archivos, excepciones y pruebas | [PRACTICAS_04_modulos_archivos_pruebas.md](PRACTICAS_04_modulos_archivos_pruebas.md) |
| SQL, SQLite, CRUD, parámetros y transacciones | [PRACTICAS_05_sql_y_datos.md](PRACTICAS_05_sql_y_datos.md) |
| Conceptos HTTP, entorno virtual y primer FastAPI | [12_preparacion_backend_fastapi.md](12_preparacion_backend_fastapi.md) |
| API, validación, CRUD, persistencia y pruebas | [PRACTICAS_02_backend_fastapi.md](PRACTICAS_02_backend_fastapi.md) |

**Resultado esperado:** una API pequeña con rutas claras, lógica separada, persistencia y pruebas. La autenticación real y los permisos requieren implementación explícita; un usuario fijo de práctica no protege una aplicación.

### Etapa 3 — LLM y salidas

Primero aprende qué hace un LLM y cómo tratar sus respuestas como datos externos que deben validarse.

| Tema | Material |
|---|---|
| LLM, prompts, límites y salidas estructuradas | [13_introduccion_a_llm.md](13_introduccion_a_llm.md) |
| Prácticas de prompts y esquemas | [PRACTICAS_03_llm_rag.md](PRACTICAS_03_llm_rag.md), prácticas 1–2 |

Una salida válida según un esquema puede seguir siendo incorrecta en significado. Valida la forma en el código y evalúa la corrección con casos representativos.

### Etapa 4 — Embeddings y recuperación

Aprende vectores y similitud antes de usar un índice vectorial. Compara recuperación semántica con una línea base léxica.

| Tema | Material |
|---|---|
| Embeddings, similitud coseno y versiones | [14_embeddings_y_vectores.md](14_embeddings_y_vectores.md) |
| Fragmentación, recuperación y generación | [15_rag_paso_a_paso.md](15_rag_paso_a_paso.md) |
| Almacenamiento vectorial, filtros y mantenimiento | [16_bases_de_datos_vectoriales.md](16_bases_de_datos_vectoriales.md) |
| Prácticas de vectores, documentos, índice y búsqueda | [PRACTICAS_03_llm_rag.md](PRACTICAS_03_llm_rag.md), prácticas 3–9 |

**Regla importante:** conserva texto u origen, metadata y permisos junto con los vectores. Un vector cercano no demuestra que el contenido sea verdadero ni autoriza a mostrarlo a cualquier usuario.

### Etapa 5 — Evaluación y FastAPI con RAG

Evalúa cada etapa por separado: ingesta, recuperación, respuesta, referencias, autorización, latencia y costo. Después integra el servicio en una API.

| Tema | Material |
|---|---|
| Métricas, conjuntos de prueba y revisión de fallos | [17_evaluacion_de_sistemas_llm.md](17_evaluacion_de_sistemas_llm.md) |
| Arquitectura RAG dentro de FastAPI | [18_rag_con_fastapi_siguiente_paso.md](18_rag_con_fastapi_siguiente_paso.md) |
| Prácticas de evaluación y endpoint RAG | [PRACTICAS_03_llm_rag.md](PRACTICAS_03_llm_rag.md), prácticas 10–12 |

**Proyecto final:** crea un asistente de documentación con una colección pequeña, fuentes citables, comportamiento de abstención, permisos probados y evaluación repetible. Consulta los criterios del mini proyecto al final del cuaderno de prácticas LLM/RAG.

## Índices de navegación

- [Índice detallado de teoría](00_indice_y_ruta.md)
- [Índice y orden de los cuadernos prácticos](PRACTICAS_indice.md)

## Consejos para profundizar

- En los ciclos, traza el valor de las variables en cada vuelta; practica tanto `while condición` como `while not condición`.
- Para colecciones y funciones, observa si hay mutación o solo una nueva referencia.
- En FastAPI, separa el contrato HTTP de la lógica de dominio y del acceso a datos.
- En RAG, registra IDs de fragmentos para poder inspeccionar por qué se recuperó cada resultado.
- Al evaluar, conserva un conjunto fijo de casos y compara cambios contra una línea base.
- No añadas modelos, rerankers o bases vectoriales adicionales hasta que una evaluación muestre qué limitación resuelven.
