# Concesionario de Vehículos

Aplicación de escritorio para administrar un inventario de vehículos de un concesionario.

## Descripción
Permite registrar vehículos, consultar por matrícula o marca, cambiar su estado mediante el registro, eliminar elementos seleccionados y ordenar el inventario por distintos criterios.

## Estructura
```text
ConcesionarioProject/
└── src/
    ├── concesionario/
    │   ├── ConcesionarioApp.java
    │   └── Vehicle.java
    └── concesionarioproject/
        └── ConcesionarioProject.java
```

- `Vehicle`: representa los datos de un vehículo.
- `ConcesionarioApp`: interfaz y operaciones de gestión.

## Conceptos aplicados
- Clases, objetos, encapsulamiento y arrays de objetos.
- Registro, búsqueda y eliminación de elementos.
- Búsqueda secuencial y binaria.
- Ordenamientos por selección, Quicksort y Shell.
- Java Swing y visualización mediante `JTable`.

## Ejecución
Abre el proyecto en **NetBeans IDE** y ejecuta `ConcesionarioApp.java` (clase principal de la interfaz). Requiere un JDK compatible.