Ejercicio 4:

## Auditoría de 50 registros

for registro_id in range(1, 51):
    if registro_id % 3 == 0:
        continue

    if registro_id == 42:
        print("Amenaza de seguridad detectada. Deteniendo el proceso.")
        break

    print(f"Procesando registro ID: {registro_id}")

El código es un script que audita una secuencia de 50 registros. Utiliza un bucle for para recorrer los números del 1 al 50. Ignora los registros que son múltiplos de 3, simulando que son registros corruptos, usando la sentencia continue. Si encuentra el registro ID 42, que representa una amenaza de seguridad, el proceso se detiene inmediatamente con break. Para los demás registros válidos, imprime un mensaje indicando que está procesando cada uno. Este enfoque permite gestionar eficientemente la auditoría, evitando registros corruptos y respondiendo a amenazas de seguridad.