
## Monitoreo semanal de uso de CPU en servidores (días laborables)

> Una empresa administra 10 servidores que soportan sistemas internos.
Para cada servidor se desea registrar el porcentaje de uso de CPU correspondiente a los días laborables de la semana: lunes a viernes (5 días).

> Los servidores y responsables son:
```
SRV-ORION-APP-01
Responsable: Linus Torvalds

SRV-ANDROMEDA-DB-01
Responsable: Edgar F. Codd

SRV-CASSIOPEIA-CORE-01
Responsable: Dennis Ritchie

SRV-URSA-MAJOR-BACKUP-01
Responsable: Richard Stallman

SRV-URSA-MINOR-MON-01
Responsable: Grace Hopper

SRV-PEGASUS-WEB-01
Responsable: Tim Berners-Lee

SRV-AQUARIUS-API-01
Responsable: Guido van Rossum

SRV-LEO-AUTH-01
Responsable: Whitfield Diffie

SRV-SCORPIUS-SEC-01
Responsable: Bruce Schneier

SRV-SAGITTARIUS-ETL-01
Responsable: Donald Knuth
```
> El objetivo es analizar la carga semanal por servidor y generar un reporte técnico.

> Desde un procedimiento principal se debe realizar lo siguiente:

===== 

1) Función obtenerListadoServidores

* Retornar la lista de servidores

2) Función obtenerListadoResponsables()

* Retornar la lista de responsables
 
3) Función: obtenerMatrizUsoCPU

* Solicitar por teclado el uso de CPU (0 a 100) para cada servidor y para cada día laborable. Almacenar los datos en una matriz bidimensional. Recuerde: Filas = servidores, Columnas = días laborables (Lun, Mar, Mié, Jue, Vie). Validar que cada valor esté en el rango 0 a 100 (si no cumple, volver a pedir el dato, usar una función que le ayude con esto).

4) Función: calcularPromedioSemanalPorServidor

Calcular el promedio semanal de CPU para cada servidor. Guardar los promedios en una estructura adecuada.

5) Función: clasificarServidores(promedios, maximos)

Para cada servidor, determinar su clasificación según estas reglas:
```
“Carga baja” si promedio < 40

“Carga media” si 40 ≤ promedio ≤ 70

“Carga alta” si promedio > 70 o máximo > 90
```
Retornar las clasificaciones.

6) Función: calcular el promedio total se consumo de CPU

7) Procedimiento: imprimirReporte

Construir un reporte en texto usando una sola cadena. Mostrar por cada servidor:
```
Servidor: <id>
Responsable: <responsable>
Promedio semanal CPU: <valor>
Clasificación: <etiqueta>

Promedio de consumo de CPU : <promedio>
```

Imprimir el reporte completo en pantalla.
