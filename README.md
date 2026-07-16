# programa-python-Fase5_JB
Ejercicio Jornada laboral

# Función para calcular el total de horas y clasificar la jornada
def calcular_horas(horas):
    total = sum(horas)

    if total > 40:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario Estándar"

    return total, clasificacion


# Matriz: [Nombre, Lunes, Martes, Miércoles, Jueves, Viernes]
recursos = [
    ["Rosa", 8, 8, 8, 8, 8],
    ["Carla", 9, 9, 8, 9, 8],
    ["Javier", 7, 8, 7, 8, 7],
    ["Antonio", 10, 9, 9, 8, 9]
]

# Procesar e imprimir resultados
print("REPORTE DE HORAS SEMANALES\n")

for recurso in recursos:
    nombre = recurso[0]
    horas = recurso[1:]

    total, clasificacion = calcular_horas(horas)

    print(f"Recurso: {nombre}")
    print(f"Total de horas: {total}")
    print(f"Clasificación: {clasificacion}")
    print("-" * 30)
