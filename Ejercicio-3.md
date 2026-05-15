Ejercicio 3:

## Sensor de temperatura

lesturas = []
for i in range(5):
    while True:
        try:
            lectura = int(input(f"Ingrese la lectura de temperatura {i + 1}: "))
            lesturas.append(lectura)
            break
        except ValueError:
            print("Por favor, ingrese un número entero válido.")

for temperatura in lesturas:
    match temperatura:
        case 0:
            print("Alerta: Punto de Congelación")
        case 100:
            print("Alerta: Punto de Ebullición")
        case _:
            estado = "Estable: Estable" if 10 <= temperatura <= 30 else "Alerta: Estado Crítico"
            print(estado)

El código es un programa que solicita al usuario 5 lecturas de temperatura y las almacena en una lista. Utiliza un bucle para asegurar que solo se ingresen números enteros válidos. Luego, repasa sobre las lecturas y aplica la estructura match-case para evaluar cada temperatura: si es 0, muestra una alerta de congelación; si es 100, muestra una alerta de ebullición. Para cualquier otra temperatura, utiliza un operador ternario interno para indicar si el estado es "Estable" (entre 10 y 30 grados) o "Crítico" (fuera de ese rango). Esto permite gestionar alertas de manera efectiva según las lecturas recibidas.