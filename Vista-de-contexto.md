# Vista de Contexto

La Vista de Contexto describe cómo los actores externos interactúan con el sistema ERP ligero.  
Este sistema permite gestionar Clientes, Productos e Inventarios, así como registrar Ventas.

## Actores Externos
- **Cliente (Usuario Final):** Persona que usa el sistema para registrar clientes, productos y ventas.
- **Vendedor:** Usuario responsable de registrar ventas.
- **Sistema de Facturación (opcional):** Podría integrarse en el futuro para facturación automática.

## Interacciones Principales
- El usuario final accede a las interfaces HTML desde el navegador.
- El frontend se comunica mediante HTTP con la API REST (Express).
- La API ejecuta reglas de negocio y realiza operaciones sobre la base de datos MySQL.

