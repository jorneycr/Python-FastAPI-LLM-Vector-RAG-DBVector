# Prácticas 4: módulos, archivos, errores y pruebas

Estas prácticas conectan los ejercicios de terminal con proyectos de backend. Usa archivos de prueba no sensibles y escribe el código en `.py`.

## Práctica 1 — Dividir un programa en módulos

Toma la agenda de contactos de [Prácticas 1](PRACTICAS_01_fundamentos_python.md) y sepárala en varios archivos:

- `modelos.py`: funciones o estructura del contacto;
- `repositorio.py`: guardar, cargar, buscar y borrar;
- `app.py`: menú y entrada/salida.

Importa solo lo que necesites. Ejecuta el programa desde la raíz del proyecto.

**Comprueba:** los nombres de archivo no ocultan módulos de Python como `json.py`, `typing.py` o `pathlib.py`.

## Práctica 2 — Rutas con `pathlib`

Crea una carpeta `datos` y un archivo de texto. Usa `pathlib.Path` para:

1. construir la ruta;
2. comprobar si existe;
3. crear la carpeta cuando haga falta;
4. leer el texto con codificación UTF-8;
5. escribir otro archivo de salida.

Prueba qué ocurre si el archivo de origen todavía no existe.

## Práctica 3 — JSON con datos persistentes

Guarda una lista de contactos como JSON y vuelve a cargarla.

**Casos para manejar:**

- archivo ausente en la primera ejecución;
- JSON mal formado;
- estructura JSON válida pero con campos inesperados;
- error de permisos de archivo.

No conviertas cualquier excepción en una lista vacía: diferencia “todavía no existe” de “el contenido está dañado”. No reemplaces un archivo válido por datos vacíos al ocurrir un error.

## Práctica 4 — Excepciones específicas

Escribe una función `cargar_contactos(ruta)` que traduzca errores de lectura o JSON a una excepción clara para la capa de aplicación. Usa `try`/`except` alrededor de la operación que puede fallar y captura tipos concretos.

**Reto:** crea una excepción propia `ErrorDeDatos` que incluya una explicación útil sin revelar detalles innecesarios.

## Práctica 5 — Pruebas unitarias de funciones

Prueba las operaciones puras de la agenda, por ejemplo:

- normalizar nombre;
- validar contacto;
- agregar contacto;
- encontrar contacto;
- calcular cantidad de contactos.

Empieza con `unittest` de la biblioteca estándar o usa `pytest` si ya lo estudiaste. Incluye casos válidos, inválidos y límites.

**Meta:** las pruebas no deben pedir datos por `input()` ni depender de que alguien escriba en la terminal.

## Práctica 6 — Pruebas de archivos temporales

Prueba guardar y cargar en una ruta temporal creada por la infraestructura de pruebas. Cada prueba debe preparar sus propios datos y no depender de archivos reales del proyecto.

Comprueba que:

- guardar y cargar conserva la información;
- un archivo ausente tiene el comportamiento acordado;
- un JSON corrupto no se interpreta como datos correctos.

## Práctica 7 — Importar sin ejecutar el menú

Asegúrate de que importar `app.py` no ejecute el menú. Encierra el punto de entrada en:

```python
if __name__ == "__main__":
    main()
```

Escribe una prueba que importe funciones de `app.py` y comprueba que no se queda esperando entrada.

## Mini proyecto — Agenda mantenible

Entrega un programa dividido en módulos con persistencia JSON, validaciones y pruebas automatizadas. Añade instrucciones breves para ejecutarlo y para ejecutar las pruebas.

### Lista de revisión

- [ ] Responsabilidades separadas entre interfaz, lógica y persistencia.
- [ ] Errores esperables se manejan de forma específica.
- [ ] Datos corruptos no se confunden con una agenda vacía.
- [ ] Las pruebas usan sus propios datos temporales.
- [ ] Importar un módulo no inicia el programa interactivo.
- [ ] Las rutas funcionan desde la raíz prevista del proyecto.
