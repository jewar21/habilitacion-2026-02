# Habilitación – Programación I

## Problema: Asignación inteligente de puestos en un bus

**Lenguaje:** Java  
**Modalidad:** Individual  
**Tiempo sugerido:** 90 minutos  
**Valor:** 5,0 puntos  
**Temas:** matrices, ciclos, condicionales, métodos, validaciones, contadores y acumuladores.

---

## Contexto

Una empresa de transporte necesita un programa para administrar la asignación de puestos de un bus.

El bus cuenta con **5 filas y 4 puestos por fila**, para un total de 20 puestos. El estado de los puestos debe almacenarse en una matriz de enteros:

- `0`: puesto disponible.
- `1`: puesto ocupado.

Los puestos se numeran para el usuario desde la fila 1 hasta la 5 y desde el puesto 1 hasta el 4.

---

## Tarifas

El precio depende de la fila asignada:

| Filas | Precio |
|---|---:|
| 1 y 2 | $30.000 |
| 3 y 4 | $25.000 |
| 5 | $20.000 |

---

## Funcionamiento requerido

### 1. Inicialización

El programa debe:

1. Crear una matriz de `5 x 4`.
2. Inicializar todos los puestos como disponibles.
3. Solicitar la cantidad de pasajeros que intentarán reservar.

La cantidad debe estar entre **1 y 20**.

### 2. Reserva de puestos

Por cada pasajero, el programa debe solicitar:

- Nombre.
- Fila deseada.
- Número de puesto deseado.

Antes de procesar la solicitud, debe validar que la fila y el puesto pertenezcan al rango permitido.

### 3. Asignación directa

Si el puesto solicitado está disponible:

- Se asigna al pasajero.
- Su estado cambia de `0` a `1`.
- Se suma el valor correspondiente al recaudo.
- Se incrementa el contador de asignaciones directas.

### 4. Reasignación automática

Si el puesto solicitado está ocupado, el sistema debe buscar automáticamente el puesto disponible más cercano dentro de la misma fila.

La cercanía se calcula utilizando la diferencia entre las posiciones.

Por ejemplo, si el pasajero solicita el puesto 3:

- El puesto 2 tiene distancia 1.
- El puesto 4 tiene distancia 1.
- El puesto 1 tiene distancia 2.

Si dos puestos tienen la misma distancia, debe asignarse el puesto con el número menor.

#### Ejemplo

Estado de la fila:

```text
Puesto:  1  2  3  4
Estado:  0  0  1  0
```

Si el pasajero solicita el puesto 3, debe asignarse el puesto 2.

Cuando se realice una reasignación:

- Debe informarse el nuevo puesto asignado.
- El puesto debe marcarse como ocupado.
- Se suma su tarifa al recaudo.
- Se incrementa el contador de pasajeros reasignados.

### 5. Solicitud rechazada

Si todos los puestos de la fila solicitada están ocupados:

- La solicitud debe rechazarse.
- El programa debe mostrar un mensaje.
- Se incrementa el contador de solicitudes rechazadas.
- No se cobra ningún valor.

El sistema no debe buscar puestos en otra fila.

---

## Resultados finales

Al terminar el procesamiento, el programa debe mostrar:

1. El mapa final del bus.
2. Cantidad de asignaciones directas.
3. Cantidad de pasajeros reasignados.
4. Cantidad de solicitudes rechazadas.
5. Total de puestos ocupados.
6. Total de puestos disponibles.
7. Porcentaje de ocupación del bus.
8. Fila con mayor cantidad de puestos ocupados.
9. Recaudo total.
10. Estado general del bus:

| Porcentaje de ocupación | Estado |
|---|---|
| Menor al 50% | Baja ocupación |
| Entre 50% y 79,99% | Ocupación media |
| 80% o más | Alta ocupación |

Si varias filas tienen la misma ocupación máxima, debe mostrarse la primera.

---

## Métodos mínimos requeridos

La solución debe implementar, como mínimo, métodos para:

```java
mostrarBus(...)
esPosicionValida(...)
buscarPuestoCercano(...)
obtenerTarifa(...)
contarPuestosOcupados(...)
buscarFilaMasOcupada(...)
```

El estudiante deberá determinar:

- Los parámetros de cada método.
- Su tipo de retorno.
- Cuáles métodos deben ser `void`.
- En qué momento debe llamarse cada método.

---

## Restricciones

- No se permite utilizar `ArrayList` ni otras colecciones.
- No se permite ordenar los puestos.
- No se permite escribir manualmente una condición independiente para cada puesto.
- La búsqueda del puesto cercano debe hacerse mediante ciclos.
- Los indicadores finales deben calcularse recorriendo la matriz.
- No se permite desarrollar toda la lógica dentro de `main`.
- Los datos inválidos deben solicitarse nuevamente.
- El programa debe compilar y ejecutarse sin errores.

---

## Ejemplo parcial

```text
Nombre: Laura
Fila deseada: 2
Puesto deseado: 3

Puesto asignado correctamente: fila 2, puesto 3
Valor: $30000
```

Si posteriormente otro pasajero solicita el mismo puesto:

```text
Nombre: Carlos
Fila deseada: 2
Puesto deseado: 3

El puesto solicitado está ocupado.
Nuevo puesto asignado: fila 2, puesto 2
Valor: $30000
```

---

## Criterios de evaluación

| Criterio | Puntos |
|---|---:|
| Creación, recorrido y visualización de la matriz | 0,70 |
| Validación de filas, puestos y cantidad de pasajeros | 0,50 |
| Asignación directa de puestos | 0,70 |
| Búsqueda correcta del puesto más cercano | 1,20 |
| Control de reasignaciones y solicitudes rechazadas | 0,50 |
| Cálculo de ocupación, fila mayor y recaudo | 0,80 |
| División adecuada en métodos | 0,40 |
| Claridad, legibilidad y funcionamiento general | 0,20 |
| **Total** | **5,00** |

---

## Entregable

El estudiante debe entregar el archivo Java solicitado por el docente y garantizar que compile y se ejecute correctamente.

> Aquí no basta con encontrar un asiento: hay que convencer a la matriz de que también lo encontró.
