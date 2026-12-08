# 11. Proyecto integrador: directorio de contactos

Este ejercicio combina variables, cadenas, entrada/salida, condiciones, ciclos, diccionarios y funciones. Después puedes ampliarlo con clases y persistencia en archivos.

## Objetivo

Crear un programa de terminal para agregar contactos, listarlos, buscar uno y salir.

## Código completo

```python
contactos = {}

def agregar_contacto(contactos):
    nombre = input("Nombre: ").strip()
    correo = input("Correo: ").strip()

    if not nombre or not correo:
        print("El nombre y el correo no pueden estar vacíos.")
        return

    contactos[nombre.lower()] = {
        "nombre": nombre,
        "correo": correo,
    }
    print("Contacto guardado.")

def listar_contactos(contactos):
    if not contactos:
        print("Todavía no hay contactos.")
        return

    for contacto in contactos.values():
        print(f"{contacto['nombre']} — {contacto['correo']}")

def buscar_contacto(contactos):
    nombre = input("Nombre a buscar: ").strip().lower()
    contacto = contactos.get(nombre)

    if contacto is None:
        print("No se encontró ese contacto.")
    else:
        print(f"{contacto['nombre']} — {contacto['correo']}")

def main():
    contactos = {}

    while True:
        print("\n1. Agregar  2. Listar  3. Buscar  4. Salir")
        opcion = input("Elige una opción: ").strip()

        if opcion == "1":
            agregar_contacto(contactos)
        elif opcion == "2":
            listar_contactos(contactos)
        elif opcion == "3":
            buscar_contacto(contactos)
        elif opcion == "4":
            print("¡Hasta luego!")
            break
        else:
            print("Opción inválida.")

if __name__ == "__main__":
    main()
```

## Qué observar

- `main()` contiene el ciclo principal y coordina acciones.
- Cada función tiene una responsabilidad concreta.
- El diccionario usa el nombre normalizado como clave, para que buscar no dependa de mayúsculas y minúsculas.
- La comprobación `if __name__ == "__main__":` ejecuta `main()` cuando se ejecuta este archivo, pero no cuando se importa como módulo.
- Los datos solo viven mientras el programa está en ejecución; el siguiente reto puede guardarlos en JSON.

## Retos para ampliarlo

1. Rechaza un contacto cuyo nombre ya exista o permite actualizarlo.
2. Añade la opción de borrar un contacto.
3. Valida que el correo contenga `@` (es una validación introductoria, no una comprobación completa de correo).
4. Guarda y carga los contactos desde un archivo JSON usando el módulo estándar `json`.
5. Crea una clase `Contacto` si eso hace el modelo más claro.
6. Escribe pruebas automatizadas para la lógica de agregar, buscar y borrar contactos.

## Puente hacia una API

En una API, cada opción del menú se convierte conceptualmente en una operación HTTP. Los contactos se representarían como recursos JSON; FastAPI recibiría la petición, validaría los datos y llamaría a la lógica de la aplicación. Antes de pasar a ello conviene sentirse cómoda/o con funciones, diccionarios, excepciones, módulos y paquetes.
