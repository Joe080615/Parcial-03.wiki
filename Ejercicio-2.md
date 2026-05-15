Ejercicio 2:

## Terminal de cobro segruo

from decimal import Decimal

total_acumulado = Decimal("0.00")

while True:
    entrada = input("Ingrese el precio del producto (o 0 para finalizar): ")

    try:
        precio = Decimal(entrada)

        if precio == 0:
            break

        total_acumulado += precio

    except ValueError:
        print("Advertencia: Por favor, ingrese un número válido.")

print(f"Total acumulado: {total_acumulado:.2f}")

El código es un terminal de cobro que permite al usuario ingresar precios de productos de forma indefinida, utilizando la clase Decimal para garantizar precisión en los montos. Un bucle while solicita precios y maneja entradas inválidas mediante un bloque try-except para capturar ValueError. Si el usuario ingresa 0, el programa finaliza y muestra el total acumulado de los precios ingresados, formateado con dos decimales. Esto asegura un manejo seguro y preciso de las transacciones.