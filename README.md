# Taller Clases y Objetos en Python

## Descripción
Este taller consiste en crear una clase llamada `Libro` para gestionar información básica de libros en una biblioteca utilizando Programación Orientada a Objetos en Python.

## Objetivos
- Comprender el uso de clases y objetos.
- Implementar constructores en Python.
- Trabajar con atributos y métodos.
- Aplicar lógica básica de disponibilidad de libros.

## Clase Libro

La clase `Libro` contiene los siguientes atributos:

- `titulo`
- `autor`
- `paginas`
- `disponible`

## Métodos implementados

### `__init__()`
Inicializa los atributos del libro.

### `prestar()`
Cambia el estado del libro a prestado.

### `devolver()`
Cambia el estado del libro a disponible.

### `informacion()`
Muestra toda la información del libro.

## Ejecución
Para ejecutar el programa:

# Taller Clases y Objetos en Python

![jercicio](img/clases_y_objetos_python.png)

# Taller de Encapsulación

## Descripción
Este taller tiene como objetivo implementar el concepto de encapsulación en Python mediante una clase llamada `CuentaBancaria`.

La clase manejará atributos privados y propiedades para controlar el acceso a los datos de manera segura.

---

## Clase CuentaBancaria

La clase contiene los siguientes atributos privados:

- `_titular`
- `_saldo`

---

## Propiedades

### `titular`
Permite obtener el nombre del titular de la cuenta, pero no modificarlo.

### `saldo`
Permite consultar y modificar el saldo de la cuenta.

Restricción:
- No se puede asignar un saldo negativo.
- Si ocurre, debe lanzarse el siguiente error:

```python
ValueError("El saldo no puede ser negativo")
```

---

## Métodos

### `depositar(cantidad)`
Incrementa el saldo únicamente si la cantidad es positiva.

Retorna:
- `True` si el depósito fue exitoso.
- `False` en caso contrario.

---

### `retirar(cantidad)`
Disminuye el saldo solo si existe dinero suficiente en la cuenta.

Retorna:
- `True` si el retiro fue exitoso.
- `False` en caso contrario.

---

## Inicialización de la clase

La clase debe inicializarse con:

- Un titular
- Un saldo inicial (por defecto será `0`)

---

## Ejemplo de ejecución

```python
cuenta = CuentaBancaria("Andrés", 1000)

print(cuenta.titular)
print(cuenta.saldo)

cuenta.depositar(500)
cuenta.retirar(200)
```
clases_y_objetos_python.py

![jercicio2](/IMG/Taller_de_Encapsulacion.png)