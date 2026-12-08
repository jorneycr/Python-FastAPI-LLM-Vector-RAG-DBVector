# 16. Bases de datos vectoriales

## ¿Para qué sirven?

Una base de datos vectorial almacena vectores y facilita encontrar los más parecidos a un vector de consulta, con filtros por metadata. En RAG, cada vector suele representar un fragmento de documento.

Registro conceptual:

```python
registro = {
    "id": "manual-02-chunk-04",
    "vector": [0.12, -0.08, 0.41],  # Vector ilustrativo; dimensiones reales dependen del modelo.
    "texto": "Para restablecer la contraseña, abre la página de acceso...",
    "metadata": {
        "documento": "manual-02",
        "seccion": "acceso",
        "idioma": "es",
        "acceso": ["soporte"],
    },
}
```

Una implementación real suele almacenar texto en la base vectorial o guardar una referencia a una base documental. La decisión depende de tamaño, permisos, latencia y requisitos de retención.

## Qué ofrece un índice vectorial

- Alta y actualización de vectores.
- Búsqueda de vecinos cercanos con una métrica determinada.
- Filtros por metadata.
- Persistencia, índices y operaciones para conjuntos de datos mayores que la memoria local.

La búsqueda aproximada puede ser mucho más rápida que una comparación exacta a gran escala, con un intercambio entre latencia y recuperación. Verifica cómo funciona el motor elegido.

## Opciones de almacenamiento para aprender

- **Lista en memoria:** buena para aprender con pocos vectores; se pierde al terminar el proceso y una búsqueda ingenua cuesta recorrer todos los vectores.
- **SQLite con extensión vectorial:** útil para experimentar de manera local con almacenamiento sencillo; comprueba el estado y compatibilidad de la extensión disponible.
- **PostgreSQL con pgvector:** permite guardar vectores junto con datos relacionales y usar SQL; apropiado si ya trabajas con PostgreSQL.
- **Servicio vectorial gestionado:** puede simplificar escalado y operación, pero agrega costo, proveedor externo y decisiones de privacidad.

No existe una opción universalmente mejor. Considera volumen, filtros, multiusuario, copias de seguridad, latencia, costos y dónde deben residir los datos.

## Operaciones típicas

La API exacta cambia según el producto, pero el flujo suele ser:

```python
# Seudocódigo. Los nombres de métodos dependen de la base de datos.
indice.insertar(id="chunk-1", vector=embedding, metadata=metadata)
resultados = indice.buscar(
    vector=embedding_de_consulta,
    limite=5,
    filtro={"idioma": "es", "tenant_id": tenant_autorizado},
)
```

Asegúrate de que `tenant_id` y los permisos se obtienen del contexto de autenticación en el servidor, no de un valor arbitrario que la persona que llama pueda cambiar.

## Índices y métricas

Los motores ofrecen distintas métricas (por ejemplo, similitud coseno, producto interno o distancia euclidiana) y diferentes estructuras de índice. La elección debe coincidir con la manera en que se produjeron y normalizaron los embeddings. Revisa la documentación de la base y del modelo.

## Versionado y mantenimiento

Guarda suficiente metadata para saber con qué modelo y proceso se creó cada vector. Si cambias el modelo, el preprocesamiento, la dimensión o la política de chunking, planifica una reindexación controlada. También define cómo borrar documentos y todos sus fragmentos asociados.

## Errores comunes

1. **Elegir una base antes de conocer el problema.** Primero mide una solución mínima y sus requisitos.
2. **Indexar vectores de dimensión distinta.** Verifica dimensión y modelo al insertar.
3. **Omitir filtros de tenant o permisos.** Puede filtrar información entre usuarios.
4. **Olvidar actualizar y borrar chunks al cambiar un documento.** Esto deja respuestas obsoletas o datos que deberían haberse eliminado.
5. **Creer que más fragmentos siempre mejoran la búsqueda.** Añaden costo, almacenamiento y más candidatos ruidosos.
6. **No probar respaldo y recuperación.** La persistencia no sustituye una estrategia de copias de seguridad.

## Ejercicios

1. Compara una búsqueda exacta en una lista pequeña con una búsqueda hipotética en un índice vectorial.
2. Diseña el esquema de un registro con ID estable, origen, versión y permisos.
3. Escribe una lista de preguntas que debes responder antes de elegir entre almacenamiento local, PostgreSQL y un servicio gestionado.
