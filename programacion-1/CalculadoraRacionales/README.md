# Calculadora de Racionales

Aplicación de escritorio en Java para realizar operaciones aritméticas con números racionales.

## Descripción
Permite ingresar dos fracciones, seleccionar una operación y visualizar el resultado simplificado tanto como fracción como en formato decimal.

## Estructura
```text
CalculadoraRacionales/
└── src/app/
    ├── Rational.java
    └── RationalCalculatorGUI.java
```

- `Rational`: modelo de número racional, normalización mediante MCD y operaciones aritméticas.
- `RationalCalculatorGUI`: interfaz gráfica y manejo de eventos.

## Conceptos aplicados
- Clases, objetos, encapsulamiento y constructores.
- Métodos, validaciones y manejo de excepciones.
- Operaciones aritméticas y normalización de fracciones.
- Java Swing (`JFrame`, `JTextField`, `JComboBox`, `JButton`).

## Ejecución
Abre el proyecto en **NetBeans IDE** y ejecuta `RationalCalculatorGUI.java`. Requiere un JDK compatible con el proyecto.