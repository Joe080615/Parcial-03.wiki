Welcome to the Parcial-03 wiki!
Ejercicio 1:

# Códigos de rastreo

codigo_rastreo = input("Ingrese el código de rastreo (AÑO-CATEGORÍA-PAÍS): ")

if not codigo_rastreo:
    print("Error: La entrada no puede estar vacía.")
else:
    categoria = codigo_rastreo.split("-")[1]
    print(f"Categoría: {categoria}")

    pais = codigo_rastreo.split("-")[-1]
    resultado = "Ruta Local" if pais == "SV" else "Ruta Internacional"
    print(resultado)

El código es un programa que clasifica paquetes según un código de rastreo en el formato AÑO-CATEGORÍA-PAÍS. Primero, solicita al usuario que ingrese el código y valida si la entrada está vacía o es None. Si la entrada no es válida, muestra un mensaje de error y termina la ejecución.
Si la entrada es correcta, el programa utiliza split('-') para obtener la categoría del paquete y la última parte del código para identificar el país. Luego, aplica un operador ternario para determinar si la ruta es "Local" (si el país es "SV") o "Internacional" en caso contrario. Este proceso permite clasificar de manera eficiente los envíos en la empresa. Por ejemplo "2026-Frutas-GTM" (Guatemala) Internacional