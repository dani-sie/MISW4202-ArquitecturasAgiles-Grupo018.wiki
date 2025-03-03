# Listado de Historias de Arquitectura de Seguridad

Este documento contiene un conjunto de historias de usuario enfocadas en garantizar la seguridad en los procesos de compra y venta dentro del sistema.

## Historias de Seguridad

| Código  | Usuario   | Nombre                                              | Descripción                                                                                                                                                                  | Responsable |
|---------|----------|-----------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|
| HAS001  | Vendedor | Protección de datos del pedido en transmisión       | **Como vendedor cuando** envío la información de un pedido de mis clientes al sistema, **quiero** que solo personas autorizadas accedan a los datos **para** garantizar confidencialidad y evitar suplantación. **Esto debe suceder el 100% de las veces**| ...|
| HAS002  | Vendedor | Restricción de acceso a datos almacenados del cliente | **Como vendedor cuando** almaceno datos personales y de compra de mis clientes, **quiero** que solo usuarios legítimos accedan **para** preservar la confidencialidad y evitar suplantación de identidad. **Esto debe suceder el 100% de las veces**| ...|
| HAS003  | Comprador | Protección de datos de compra durante la transmisión | **Como comprador cuando** realizo un pedido en la tienda en línea, **quiero** que la dirección de entrega y el monto sean protegidos durante la transmisión **para** garantizar la integridad. **Esto debe suceder el 100% de las veces**            | ...|
| HAS004  | Comprador | Protección contra modificaciones no autorizadas en pedidos | **Como comprador cuando** consulto un pedido creado, **quiero** que la información de mi orden solo pueda ser modificada por actores autorizados **para** mantener su integridad. **Esto debe suceder el 100% de las veces** | ...|
| HAS005  | Vendedor | Registro inalterable de transacciones en transmisión | **Como vendedor cuando** registro una venta, **quiero** que cada transacción quede firmada y registrada **para** que ninguna de las partes pueda negarla después.  **Esto debe suceder el 100% de las veces**                                      | ...|
| HAS006  | Comprador | Garantía de validez del pago y aceptación de compra | **Como comprador cuando** confirmo mi compra, **quiero** que exista un registro inviolable de mi aceptación y pago **para** garantizar la autenticidad de la transacción.  **Esto debe suceder el 100% de las veces**                             | ...|
| HAS007  | Vendedor | Cifrado de datos bancarios en transmisión           | **Como vendedor cuando** transmito datos bancarios al procesador de pagos, **quiero** que la información viaje cifrada **para** preservar la confidencialidad y evitar divulgaciones no autorizadas. **Esto debe suceder el 100% de las veces**  | ...|
| HAS008  | Vendedor | Protección de información sensible almacenada       | **Como vendedor cuando** guardo datos sensibles de mis clientes en la base de datos, **quiero** que los mismos estén cifrados y con acceso restringido **para** prevenir divulgación o robo.   **Esto debe suceder el 100% de las veces**                   | ... |
| HAS009  | Comprador | Disponibilidad del sistema al comprar en línea     | **Como comprador cuando** accedo a mi carrito de compras, **quiero** poder navegar y completar la compra sin interrupciones **para** garantizar una experiencia fluida y sin interrupciones.  **Esto debe suceder el 100% de las veces**                        | ...|
| HAS010  | Vendedor | Garantía de acceso continuo a la base de datos  | **Como vendedor cuando** actualizo inventario o reviso pedidos, **quiero** que la plataforma permanezca disponible sin bloqueos **para** asegurar la continuidad de las ventas. **Esto debe suceder el 100% de las veces**                      | ...|
| HAS011  | Comprador | Control de permisos en solicitudes al servidor     | **Como comprador cuando** realizo peticiones al servidor, **quiero** que el sistema valide mis permisos **para** impedir que pueda escalar privilegios y acceder a funciones de administrador.  **Esto debe suceder el 100% de las veces**          | ...|
| HAS012  | Vendedor | Control de accesos administrativos en la plataforma | **Como vendedor cuando** gestiono mis productos, **quiero** que solo los administradores puedan acceder a la configuración global **para** evitar accesos no autorizados. **Esto debe suceder el 100% de las veces**                     | ...|

## Revisión
| Criterio      | Comentario                                        | Realizado por         |
|---------------|---------------------------------------------------|-----------------------|
| Forma         |  | |
| Completo      |  | |
| Consistente   |  | |
| Independiente |  | |
