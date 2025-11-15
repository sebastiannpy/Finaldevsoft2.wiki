# Vista de Información (ERD)

## Entidades Principales
### Cliente
- id
- name
- email

### Producto
- id
- name
- description
- precio
- stock

### Venta
- id
- client_id (FK)
- product_id (FK)
- cantidad
- total

## Relaciones
- Un **Cliente** puede tener muchas **Ventas**.
- Un **Producto** puede pertenecer a muchas **Ventas**.
- Una Venta siempre pertenece a un Cliente y a un Producto.
