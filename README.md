# Halcon Web App

Proyecto inicial para la aplicacion web de seguimiento de pedidos de Halcon, distribuidora de materiales de construccion.

## Objetivo

Automatizar el proceso interno de pedidos, permitir a los clientes consultar el estado de sus ordenes y dar al personal administrativo herramientas para registrar, actualizar, buscar, restaurar y dar seguimiento a pedidos.

## Alcance Inicial

- Consulta publica por numero de cliente y numero de factura.
- Dashboard administrativo por roles.
- Gestion de usuarios por administrador.
- Registro de pedidos por ventas.
- Control de estados del pedido: Ordered, In process, In route y Delivered.
- Carga de evidencias fotograficas por ruta.
- Eliminacion logica y restauracion de pedidos.

## Roles

- Administrador
- Sales
- Purchasing
- Warehouse
- Route

## Estructura Sugerida

```text
halcon-web-app/
  docs/
    analysis.md
  README.md
  .gitignore
```

## Metodologia

Se propone Scrum con sprints cortos de una a dos semanas, ya que el proyecto requiere validacion constante con el cliente y entregas incrementales de funcionalidades.

