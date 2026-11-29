# Sistema de Gestión de Pedidos

Aplicación Java para representar el proceso de gestión de pedidos y sus entidades relacionadas.

## Descripción
Modela clientes personales y corporativos, productos, líneas de pedido, pedidos y vendedores. La interfaz permite trabajar con el modelo de dominio.

## Estructura
```text
SistemaDeGestionPedidos/
└── src/
    ├── modelo/
    │   ├── Cliente.java
    │   ├── ClienteCorporativo.java
    │   ├── ClientePersonal.java
    │   ├── Producto.java
    │   ├── LineaPedido.java
    │   ├── Pedido.java
    │   └── Vendedor.java
    ├── principal/Main.java
    └── vista/VentanaPrincipal.java
```

## Conceptos aplicados
- Diseño de un modelo de dominio orientado a objetos.
- Herencia y especialización de clientes.
- Encapsulamiento y relaciones entre objetos.
- Composición de pedidos a partir de líneas y productos.
- Organización en paquetes y GUI con Swing.

## Ejecución
Abre el proyecto en **NetBeans IDE** y ejecuta `principal.Main`. Requiere un JDK compatible.