# 10. Programación orientada a objetos (POO)

La POO organiza un programa alrededor de objetos que combinan estado (datos) y comportamiento (métodos). No es la única forma de programar Python: suele funcionar bien combinar funciones, colecciones y clases según el problema.

## Encapsulación

La encapsulación consiste en agrupar datos y operaciones relacionadas, exponiendo una interfaz clara. En Python, un guion bajo inicial (`_saldo`) indica por convención que un atributo es interno; no es una barrera de seguridad estricta.

```python
class Cuenta:
    def __init__(self, titular, saldo_inicial=0):
        self.titular = titular
        self._saldo = saldo_inicial

    def depositar(self, cantidad):
        if cantidad <= 0:
            raise ValueError("La cantidad debe ser positiva")
        self._saldo += cantidad

    @property
    def saldo(self):
        return self._saldo

cuenta = Cuenta("Rafa", 50)
cuenta.depositar(25)
print(cuenta.saldo)
```

`@property` permite acceder a un método como si fuera un atributo. Úsalo cuando aporte una interfaz útil, no para complicar una clase sencilla.

## Abstracción y responsabilidad

La abstracción representa lo que otros componentes necesitan saber y oculta detalles que no necesitan conocer. Una clase o servicio debe tener una responsabilidad comprensible. Por ejemplo, un servicio de notificaciones coordina el envío; el canal concreto implementa cómo se envía.

No conviertas cada sustantivo del problema en una clase. Una función puede ser una abstracción más simple cuando no hace falta conservar estado.

## Herencia

Una clase puede derivar de otra y reutilizar o especializar su comportamiento. `super()` llama a la implementación de la clase base.

```python
class Notificacion:
    def __init__(self, destinatario):
        self.destinatario = destinatario

    def enviar(self):
        return f"Enviando notificación a {self.destinatario}"

class NotificacionEmail(Notificacion):
    def __init__(self, destinatario, asunto):
        super().__init__(destinatario)
        self.asunto = asunto

    def enviar(self):
        return f"Correo '{self.asunto}' enviado a {self.destinatario}"
```

La herencia es útil cuando existe una relación genuina de “es un”. Para reutilizar funcionalidades sin una jerarquía rígida, suele ser mejor la composición.

## Composición

La composición crea objetos que contienen o usan otros objetos. Modela una relación “tiene un”.

```python
class Motor:
    def arrancar(self):
        return "Motor en marcha"

class Vehiculo:
    def __init__(self, motor):
        self.motor = motor

    def arrancar(self):
        return self.motor.arrancar()

vehiculo = Vehiculo(Motor())
print(vehiculo.arrancar())
```

## Polimorfismo

Distintos objetos pueden responder a la misma operación de maneras diferentes. En Python normalmente basta con que los objetos ofrezcan el método esperado; no siempre hace falta heredar de una clase común.

```python
class NotificadorConsola:
    def enviar(self, mensaje):
        return f"Consola: {mensaje}"

class NotificadorMemoria:
    def enviar(self, mensaje):
        return f"Guardado: {mensaje}"

def avisar(notificador, mensaje):
    print(notificador.enviar(mensaje))
```

## Métodos especiales y protocolo de objetos

Los métodos especiales, llamados a menudo “dunder” porque empiezan y terminan con doble guion bajo, permiten que los objetos participen en operaciones del lenguaje. Algunos ejemplos son `__init__`, `__repr__`, `__str__`, `__eq__` y `__len__`.

```python
class Caja:
    def __init__(self, elementos):
        self.elementos = list(elementos)

    def __len__(self):
        return len(self.elementos)

    def __repr__(self):
        return f"Caja({self.elementos!r})"

caja = Caja(["llaves", "libreta"])
print(len(caja))
print(caja)
```

Implementa un método especial solo cuando el comportamiento natural del objeto lo justifique. No llames métodos `__dunder__` directamente si existe una operación normal como `len(objeto)`.

## Excepciones

Las excepciones permiten representar errores. Puedes lanzar una excepción con `raise` y manejar una excepción esperada con `try`/`except`.

```python
def dividir(a: float, b: float) -> float:
    if b == 0:
        raise ValueError("El divisor no puede ser cero")
    return a / b

try:
    print(dividir(10, 0))
except ValueError as error:
    print(f"No se pudo calcular: {error}")
```

Captura excepciones específicas que puedas manejar; evitar `except:` sin tipo, porque puede ocultar errores inesperados.

## Errores comunes

1. **Crear una jerarquía de herencia demasiado profunda.** Mantén las relaciones simples; considera composición.
2. **Usar clases sin una responsabilidad clara.** Cada clase debe representar un concepto útil para el dominio.
3. **Pensar que `_atributo` es privado de manera estricta.** Es una convención para indicar uso interno.
4. **Capturar cualquier excepción y continuar como si nada.** Maneja solo los errores que puedas resolver o comunicar correctamente.
5. **Confundir validación de dominio con validación de API.** Las reglas importantes deben seguir siendo correctas aunque el objeto se use fuera de una solicitud web.
6. **Usar herencia solo para reutilizar código.** Evalúa composición o funciones compartidas antes de crear una relación “es un”.
7. **Exponer operaciones peligrosas directamente desde un objeto.** Mantén las reglas del dominio dentro de métodos que protejan su estado.
8. **Capturar una excepción demasiado pronto y ocultarla.** Maneja el error donde se puede tomar una decisión útil o traducirlo al límite apropiado.
9. **Implementar métodos mágicos por curiosidad.** Cada protocolo debe tener semántica coherente y esperada para el tipo.

## POO y FastAPI

FastAPI no exige que construyas toda tu aplicación con clases. Es común usar funciones para endpoints, modelos de datos para validar solicitudes y clases cuando representan servicios o recursos con estado. Empieza con funciones y estructuras simples; añade clases donde mejoren la organización.

## Ejercicios

1. Añade a `Cuenta` un método para retirar dinero y rechaza un retiro mayor al saldo.
2. Crea dos clases de notificador con el mismo método `enviar()` y usa ambas desde una misma función.
3. Modela una biblioteca que contiene una lista de libros usando composición.
4. Implementa `__len__` en una colección propia y úsala con `len()`.
5. Escribe una función que opere sobre dos implementaciones distintas del mismo protocolo sin preguntar su clase.
6. Decide si cada caso requiere función, clase, herencia o composición: conversión de temperatura, cuenta bancaria, notificador intercambiable y motor de vehículo. Justifica cada decisión.
