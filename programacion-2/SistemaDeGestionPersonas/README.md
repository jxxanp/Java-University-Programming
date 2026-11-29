# Sistema de Gestión de Personas

Aplicación de escritorio para representar y gestionar diferentes tipos de personas.

## Descripción
Modela una persona como entidad base y especializa sus datos en clientes y empleados. La aplicación presenta la información mediante una interfaz gráfica.

## Estructura
```text
SistemaDeGestionPersonas/
└── src/
    ├── modelo/
    │   ├── Persona.java
    │   ├── Cliente.java
    │   └── Empleado.java
    ├── principal/Main.java
    └── vista/VentanaPrincipal.java
```

## Conceptos aplicados
- Herencia y jerarquías de clases.
- Encapsulamiento y reutilización de atributos y métodos.
- Modelado de entidades de dominio.
- Separación de clases de modelo y vista.
- Interfaz gráfica con Java Swing.

## Ejecución
Abre el proyecto en **NetBeans IDE** y ejecuta `principal.Main`. Requiere un JDK compatible.