# Prácticas 2: backend y FastAPI

Trabaja estas prácticas después de las bases de Python. Usa un entorno virtual y mantén secretos fuera del código. Empieza cada ejercicio sin depender de una base de datos o de un proveedor LLM.

## Preparar el proyecto

1. Crea una carpeta de proyecto separada de las notas.
2. Crea un entorno virtual con `python -m venv .venv` y actívalo.
3. Comprueba `python --version` y `python -m pip --version`.
4. Instala FastAPI y un servidor ASGI usando las instrucciones vigentes de la documentación oficial.
5. Añade `.venv/` y archivos con secretos a `.gitignore`.

---

## Práctica 1 — API de estado

Crea una aplicación FastAPI con:

- `GET /health` que devuelva `{"status": "ok"}`;
- `GET /` que devuelva un mensaje de bienvenida.

**Verifica:** inicia el servidor siguiendo la guía actual de FastAPI y consulta ambos endpoints desde la documentación interactiva o un cliente HTTP.

**Reto:** incluye versión de la aplicación en la respuesta de `/health`.

---

## Práctica 2 — Modelo de entrada y salida

Crea un modelo Pydantic `TareaEntrada` con título no vacío y una descripción opcional. Crea un modelo de salida con identificador, título y estado.

Añade `POST /tareas` que acepte una tarea y la guarde temporalmente en memoria.

**Prueba:** título normal, título vacío, campo faltante y tipos incorrectos. Observa qué respuestas produce FastAPI para entradas inválidas.

---

## Práctica 3 — CRUD temporal

Implementa estas rutas usando una colección en memoria:

- `POST /tareas`: crear;
- `GET /tareas`: listar;
- `GET /tareas/{tarea_id}`: buscar una;
- `PATCH /tareas/{tarea_id}`: actualizar campos;
- `DELETE /tareas/{tarea_id}`: eliminar.

Devuelve un error HTTP apropiado cuando el ID no existe. No asumas que los datos en memoria sobreviven un reinicio.

**Casos de prueba:** lista vacía, ID existente, ID inexistente, actualización parcial y borrado repetido.

---

## Práctica 4 — Separar lógica de rutas

Mueve operaciones de tareas a funciones de servicio y deja los endpoints responsables de traducir entrada y salida HTTP.

**Meta:** las funciones principales de crear, buscar y eliminar se pueden probar sin arrancar el servidor.

**Reto:** añade pruebas automatizadas para servicio y rutas con un cliente de pruebas compatible con las versiones instaladas.

---

## Práctica 5 — Persistencia local

Guarda las tareas en JSON o en SQLite. Implementa lectura inicial, escritura y manejo claro de errores de archivo.

**Reglas:**

- no sobrescribas el archivo completo con datos vacíos al fallar una lectura;
- prueba archivo inexistente, archivo JSON mal formado y datos válidos;
- no guardes credenciales dentro del archivo de datos;
- explica la diferencia entre persistencia y almacenamiento en memoria.

**Reto:** migra después a una base de datos relacional y compara los cambios necesarios.

---

## Práctica 6 — Dependencias y usuario simulado para pruebas

Crea una dependencia de FastAPI que devuelva el usuario actual. En este ejercicio local puedes usar un usuario fijo únicamente como mecanismo de prueba.

Después diseña qué necesitarías para sustituirlo por autenticación real: cómo se verifica la credencial, cómo se obtiene el usuario y dónde se autorizan las operaciones.

**Importante:** no publiques esta dependencia fija como autenticación real ni confíes en un ID de usuario enviado sin verificar.

---

## Práctica 7 — Errores y validación

Añade límites razonables a los campos, maneja IDs inválidos y devuelve errores HTTP consistentes. Separa errores de validación, recurso no encontrado y fallos internos.

**Comprueba:** un error interno no debe revelar trazas, secretos ni detalles privados a quien llama.

---

## Mini proyecto — API de tareas

Integra las prácticas en una API pequeña:

- CRUD de tareas;
- esquema de entrada y respuesta;
- persistencia;
- filtros por estado;
- pruebas automatizadas;
- documentación automática revisada;
- configuración desde entorno para valores no secretos y secretos;
- manejo consistente de errores.

## Reto posterior — Endpoint de preguntas (sin RAG todavía)

Crea el esquema HTTP de `POST /preguntar` con una pregunta no vacía y un límite de longitud. Por ahora, el servicio devuelve una respuesta fija de demostración y una lista vacía de referencias.

No llames todavía a un proveedor real. Primero verifica validación, contrato JSON, pruebas y manejo de errores. En la siguiente práctica se conectará recuperación y generación.

## Lista de revisión

- [ ] Entorno virtual activo y dependencias instaladas ahí.
- [ ] No hay claves ni contraseñas en el código.
- [ ] Las rutas tienen modelos de entrada/salida claros.
- [ ] La lógica de negocio se puede probar sin HTTP.
- [ ] Se prueban casos válidos y de error.
- [ ] Los permisos se verifican en el servidor.
- [ ] Los errores públicos no filtran detalles internos.
