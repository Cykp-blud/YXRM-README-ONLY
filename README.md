# README - Comandos y Funciones YXRM 

Este documento esta pensado para otras personas (staff y administradores).

## Comandos del Bot

### Comandos generales
- `/ping`: muestra la latencia del bot.
- `/botinfo`: muestra informacion basica del bot.
- `/rename <nuevo_nombre>`: renombra el ticket u orden actual.
- `/nuke`: limpia el canal actual.

### Comandos de giveaways
- `/gstart <duracion> <ganadores> <premio>`: inicia un giveaway.
- `/gend <message_id>`: termina un giveaway al instante.
- `/greroll <message_id>`: vuelve a elegir ganador(es).

### Comandos de tickets
- `/ticket-setup <canal>`: crea el panel de tickets.
- `/ticket-log-channel <canal>`: define canal de logs de tickets.
- `/ticket-role-add <rol>`: agrega rol de soporte para tickets.
- `/ticket-role-remove <rol>`: quita rol de soporte para tickets.
- `/ticket-roles-list`: muestra roles de soporte activos.
- `/ticket-add <usuario>`: agrega un usuario al ticket actual.
- `/ticket-remove <usuario>`: quita un usuario del ticket actual.
- `/ticket-close`: cierra el ticket actual.

### Comandos de tienda/ventas
- `/shop-setup <canal>`: crea el panel de compras.
- `/producto-crear ...`: crea un producto nuevo.
- `/producto-eliminar <id>`: elimina un producto.
- `/producto-editar <id> <nuevo_precio>`: edita precio de producto.
- `/productos-lista`: lista los productos.
- `/add-stock <id> <cantidad>`: suma stock a un producto.
- `/remove-stock <id> <cantidad>`: resta stock a un producto.
- `/payment-config ...`: configura metodos de pago.
- `/verification-channel <canal>`: canal para verificar comprobantes.
- `/feedback-channel <canal>`: canal para feedback de clientes.
- `/rol-ver <rol>`: rol que revisa comprobantes.
- `/sales-log-channel <canal>`: canal de logs de ventas.
- `/support-role-add <rol>`: agrega rol de soporte en ordenes.
- `/support-role-remove <rol>`: quita rol de soporte en ordenes.

### Comando de sincronizacion (prefijo)
- `sync` (prefijo tradicional, no slash): sincroniza comandos de aplicacion.
