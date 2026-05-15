Ejercicio 5:

## Nombre del usuario

nombre_completo = input("Ingrese su nombre completo (Nombre y Apellido): ")

nombres = nombre_completo.split()

nombres_invertidos = nombres[::-1]

for palabra in nombres_invertidos:
    for letra in palabra:
        print(letra, end=".")
    print()

El código solicita al usuario su nombre completo y lo convierte en una lista de palabras utilizando .split(). Luego, invierte el orden de las palabras con slicing [::-1], colocando el apellido antes que el nombre. Utiliza un bucle anidado para recorrer cada palabra y, dentro de ese bucle, cada letra de la palabra, imprimiendo las letras separadas por puntos. Finalmente, se añade una nueva línea después de cada palabra, creando un formato claro y estructurado.