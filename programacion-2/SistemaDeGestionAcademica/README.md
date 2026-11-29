# Sistema de Gestión Académica

Proyecto Java que modela entidades de un sistema académico mediante una jerarquía de clases.

## Descripción
Representa personas vinculadas al ámbito académico, incluyendo alumnos e instructores, a partir de una entidad base y una clase Persona.

## Estructura
```text
SistemaDeGestionAcademica/
└── src/
    ├── modelo/
    │   ├── BusinessEntityBase.java
    │   ├── Persona.java
    │   ├── Alumno.java
    │   └── Instructor.java
    ├── principal/Main.java
    └── vista/VentanaPrincipal.java
```

## Conceptos aplicados
- Herencia multinivel.
- Clases abstractas y abstracción.
- Sobrescritura de métodos.
- Modelado de entidades y reutilización de código.
- Separación entre modelo, punto de entrada y vista.
- Java Swing.

## Ejecución
Abre el proyecto en **NetBeans IDE** y ejecuta `principal.Main`. Requiere un JDK compatible.