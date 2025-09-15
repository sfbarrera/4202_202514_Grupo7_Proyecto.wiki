# Backlog de Arquitectura - Proyecto Grupo 7

A continuación, se presenta las 10 ASR’s (historias de usuario de arquitectura) identificadas a partir de la lectura del proyecto del curso. 

| Id      | Nombre                                                 | Atributo de Calidad|
|---------|--------------------------------------------------------|--------------------|
| HUA01   | [Suplantación – Transmisión] Como cliente institucional, cuando inicio sesión o ejecuto operaciones sensibles desde un dispositivo/ubicación no reconocidos, dado que el sistema opera normalmente, quiero que se valide mi identidad en cada solicitud y se requiera un segundo factor, para impedir que alguien se haga pasar por mí. Esto debe suceder 100% de las veces.         | Confidencialidad |
| HUA02   | [Suplantación – Almacenamiento] Como cliente institucional, cuando consulto precios negociados e historial de pedidos, dado que el sistema opera normalmente, quiero que solo mi cuenta (y roles autorizados) puedan leer esos datos almacenados, para proteger información contractual. Esto debe suceder 100% de las veces.         | Confidencialidad     |
| HUA03   | [Alteración – Transmisión] Como cliente institucional, cuando creo/actualizo un pedido (cantidades, dirección, método de entrega), dado que el sistema opera normalmente, quiero que únicamente yo pueda modificar esos valores durante la solicitud y que se rechacen alteraciones en tránsito, para garantizar la exactitud del pedido. Esto debe suceder 100% de las veces.         | Integridad      |
| HUA04   | [Alteración – Almacenamiento] Como empleado de Compras, cuando actualizo el precio de un ingrediente ofrecido por un proveedor, dado que el sistema opera normalmente, quiero que solo los roles Compras/Admin puedan registrar cambios y que modificaciones no autorizadas se rechacen, para mantener la consistencia de precios. Esto debe suceder 100% de las veces.         | Integridad      |
| HUA05   | [Repudio – Auditoría de cambios] Como empleado de Inventario, cuando ajusto stock, lotes o fechas de vencimiento, dado que el sistema opera normalmente, quiero que cada operación quede registrada en una traza inmutable (quién, cuándo, desde dónde y qué cambió), para impedir el repudio de acciones. Esto debe suceder 100% de las veces.         | Integridad     |
| HUA06   | [Repudio – Eliminaciones] Como empleado de Compras, cuando elimino una oferta de proveedor o desasocio un ingrediente, dado que el sistema opera normalmente, quiero que la eliminación sea controlada (soft-delete) y quede evidenciada con auditoría completa, para evitar el repudio y conservar el historial. Esto debe suceder 100% de las veces.         | Integridad   |
| HUA07   |          | Latencia      |
| HUA08   |          | Latencia      |
| HUA09   |          | Escalabilidad |
| HUA10   |          | Escalabilidad |