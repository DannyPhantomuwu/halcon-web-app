# Analisis Inicial - Halcon Web App

## Problema

Halcon necesita una aplicacion web para automatizar el seguimiento de pedidos y mejorar el control interno entre ventas, almacen, compras y ruta.

## Usuarios Principales

- Cliente: consulta el estado de su pedido.
- Administrador: gestiona usuarios y roles.
- Ventas: registra pedidos.
- Almacen: prepara pedidos y actualiza el avance.
- Compras: gestiona materiales faltantes.
- Ruta: carga evidencias y confirma entregas.

## Estados Del Pedido

1. Ordered
2. In process
3. In route
4. Delivered

## Requisitos Funcionales

- Registrar pedidos con numero de factura, numero de cliente, datos fiscales, fecha, direccion y notas.
- Buscar pedidos por factura, cliente, fecha o estado.
- Actualizar el estado del pedido segun el flujo operativo.
- Subir fotografia de unidad cargada y evidencia de entrega.
- Eliminar pedidos de forma logica.
- Consultar y restaurar pedidos eliminados.

