# Tienda de Ofertas

Aplicación de escritorio que calcula el valor de una compra al por mayor y aplica descuentos y obsequios según la cantidad adquirida.

## Descripción
El usuario ingresa el precio, indica si corresponde a unidad o docena y registra la cantidad de docenas. La aplicación muestra el monto de compra, descuento, total a pagar y unidades de obsequio.

## Estructura
```text
TiendaOfertas/
└── src/app/
    ├── Purchase.java
    └── PurchaseGUI.java
```

- `Purchase`: calcula los valores de la compra y las promociones.
- `PurchaseGUI`: interfaz gráfica para ingresar datos y consultar resultados.

## Conceptos aplicados
- Clases, objetos, atributos, métodos y encapsulamiento.
- Condicionales y reglas de negocio.
- Cálculos de porcentajes y descuentos por volumen.
- Validación de entradas y manejo de excepciones.
- Java Swing y manejo de eventos.

## Ejecución
Abre el proyecto en **NetBeans IDE** y ejecuta `PurchaseGUI.java`. Requiere un JDK compatible con el proyecto.