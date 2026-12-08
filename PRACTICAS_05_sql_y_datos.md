# Prácticas 5: SQL y persistencia de datos

Una API suele necesitar datos persistentes. Estas prácticas presentan SQL relacional antes de añadir una base vectorial. Puedes comenzar con SQLite, que viene con Python, sin configurar un servidor.

## Práctica 1 — Diseñar tablas

Diseña una tabla `tareas` con:

- identificador único;
- título obligatorio;
- descripción opcional;
- estado;
- fecha de creación.

Escribe qué campos no deben ser nulos y cuáles deberían ser únicos. Piensa qué pasa si el título está vacío o el estado no pertenece a los valores admitidos.

## Práctica 2 — Crear la base con SQLite

Usa `sqlite3` de la biblioteca estándar para crear una base local y la tabla `tareas`. Inserta tres tareas y consulta todas.

**Comprueba:** cierra y vuelve a abrir el programa; verifica que los datos persisten.

## Práctica 3 — CRUD SQL

Implementa funciones separadas para:

- crear tarea;
- buscar por ID;
- listar tareas;
- actualizar estado;
- borrar tarea.

Prueba cada función tanto con identificadores existentes como inexistentes.

## Práctica 4 — Consultas parametrizadas

Usa parámetros de la biblioteca (`?` con SQLite) en toda consulta que incluya datos externos.

Prueba insertar un título como `"revisar 'comillas' y texto"` y búscalo correctamente.

**No construyas SQL concatenando valores del usuario.** El ejercicio enseña una regla de seguridad importante contra inyección SQL.

## Práctica 5 — Restricciones e integridad

Añade restricciones de base de datos para campos obligatorios y estados permitidos. Intenta insertar deliberadamente valores inválidos y observa el error. Decide cómo traducir ese error en un resultado claro para el dominio o la API.

## Práctica 6 — Usar SQL desde FastAPI

Conecta el servicio de tareas del [cuaderno de FastAPI](PRACTICAS_02_backend_fastapi.md) con la capa de persistencia. Mantén las consultas fuera de los endpoints.

**Prueba:** reinicia el servidor y verifica que los datos siguen disponibles. Añade pruebas para crear, consultar, actualizar y borrar.

## Práctica 7 — Transacciones

Implementa una operación que modifique más de una tabla y asegúrate de que todos los cambios se confirmen juntos o se reviertan juntos al ocurrir un error.

Describe con tus palabras el propósito de una transacción y prueba una falla intermedia intencional.

## Práctica 8 — Índices y medición

Añade varias miles de tareas de prueba usando datos generados localmente. Mide una búsqueda por un campo que tenga un índice y compárala con una búsqueda sin índice.

No concluyas que una consulta es rápida o lenta a partir de una sola ejecución: repite y compara con el mismo conjunto de datos.

## Comparación: relacional y vectorial

Responde con ejemplos de tu proyecto:

- ¿Qué datos son relacionales y requieren integridad transaccional?
- ¿Qué texto requiere búsqueda semántica?
- ¿Qué metadata debe acompañar a cada fragmento vectorial?
- ¿Cómo vincularías un vector a su documento y permisos?
- ¿Qué operación debería eliminar tanto el documento como sus fragmentos indexados?

## Mini proyecto — API de tareas con base de datos

Extiende tu API para guardar datos en SQLite, usa consultas parametrizadas, define restricciones, separa repositorio de servicio y prueba el comportamiento tras reiniciar.

### Lista de revisión

- [ ] Ninguna consulta concatena texto de usuario.
- [ ] La base mantiene integridad aun si el endpoint recibe datos inesperados.
- [ ] Los errores se convierten en respuestas adecuadas sin exponer SQL interno.
- [ ] Las pruebas cubren existencia y ausencia de registros.
- [ ] La capa HTTP no contiene las consultas SQL.
- [ ] Los archivos de base de datos de prueba no contienen datos sensibles.
