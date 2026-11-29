# Gestión de Trabajadores

Aplicación de escritorio para registrar y consultar información de trabajadores.

## Descripción
Administra trabajadores mediante un arreglo de objetos. Incluye operaciones de registro, búsqueda por código, eliminación, ordenamiento y análisis de salarios.

## Estructura
```text
TrabajadoresProject/
└── src/com/miempresa/trabajadores/
    ├── Trabajador.java
    ├── VectorTrabajadores.java
    └── MainFrame.java
```

- `Trabajador`: modelo con datos personales y laborales.
- `VectorTrabajadores`: operaciones sobre el arreglo de trabajadores.
- `MainFrame`: interfaz gráfica.

## Conceptos aplicados
- Clases, objetos, encapsulamiento y arrays de objetos.
- Validación de códigos únicos.
- Búsqueda, eliminación y ordenamiento burbuja.
- Cálculo de promedio y comparación de salarios.
- Java Swing y tablas (`JTable`).

## Ejecución
Abre el proyecto en **NetBeans IDE** y ejecuta `MainFrame.java`. Requiere un JDK compatible.