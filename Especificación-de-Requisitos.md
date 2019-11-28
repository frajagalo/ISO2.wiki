En esta sección se describe el comportamiento que debe tener el software a desarrollar. Cada uno de los epígrafes que aparecen a continuación se corresponden con un caso de uso. 

* Reservar Box
Los clientes de los talleres pueden llamar por teléfono para reservar un box.

* Asignar Box
Si el usuario llega con tiempo al taller se le asigna el box

* Asignar mecánico
Si el usuario llega con tiempo al taller el jefe de taller le asigna un mecánico

* Cancelar cita
Si pasados 20 minutos de la hora de la cita el cliente no acude al taller el sistema cancela la reserva

* Cambiar estado
El sistema cambia el estado del box según el estado. Los posibles estados son:
• Libre: si nadie la ha reservado
• Reservada: si alguien ha hecho una reserva
• Ocupada: cuando los mecánicos están usando el box
• Pidiendo: Si el mecánico está elaborando una lista de repuesto que se necesita
• En espera de respuesta: si los mecánicos están esperando los repuestos necesarios
• Servidos: si los mecánicos están reemplazando las piezas que han pedido
• Esperando la cuenta: si los clientes están satisfechos con la reparación y han pedido la cuenta.
• Pagando: si los clientes ya tienen la cuenta en el box.
• En Preparación: cuando los clientes se han retirado del box, y los mecánicos están preparando

* Calcular tiempo de reparación 
El sistema calcula el tiempo que dura cada reparación. 


