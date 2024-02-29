| Código | Descripción | Rol | Usuario Funcional |
|--------|-------------|-----|--------------------|
| REQ-01 | Permitir a los clientes solicitar una cita | Cliente | Todos los clientes |
|        | El sistema permitirá al cliente ingresar a la plataforma de citas en línea. El cliente selecciona la opción "Solicitar Cita" y se le presenta una pantalla donde puede ingresar detalles como (nombre, correo electrónico, número documento y número de teléfono). Además, puede elegir la sede, servicio deseado y fecha preferida utilizando un calendario interactivo. Después de confirmar la solicitud, el sistema muestra una pantalla de resumen y el cliente recibe automáticamente una confirmación por correo electrónico con todos los detalles de la cita, indicando que "su cita ha sido asignada para el día / a la hora /. Recuerde estar 15 minutos con antelación a su cita y tenga en cuenta que, de ser llamado y no presentarse, su cita será cancelada automáticamente." | | || Cliente | Todos los clientes |
| REQ-02 | Mostrar la disponibilidad de servicios | Cliente | Todos los clientes |
|        | El sistema permite al cliente acceder a la plataforma de citas en línea, navegar a la sección de "Disponibilidad de Servicios" y visualizar una lista de sedes disponibles. Al seleccionar una sede, se despliegan los servicios ofrecidos junto con información detallada sobre horarios y fechas disponibles. | | |
| REQ-03 | Asignar automáticamente turnos de citas | Sistema | Sistema |
|        | El sistema verifica automáticamente la disponibilidad de empleados y horarios. Utiliza un algoritmo de asignación para asignar automáticamente un turno que cumple con las preferencias del cliente. Además, envía una notificación al cliente con todos los detalles de la cita, asegurando una gestión eficiente y comunicación oportuna. | | |
| REQ-04 | Envío de Confirmación por Correo Electrónico | Sistema | Cliente |
|        | El sistema genera automáticamente una confirmación al agendar una cita, incluyendo detalles esenciales como fecha, hora, ubicación y nombre del empleado designado. Proporciona instrucciones claras para que el cliente siga las acciones necesarias, como llegar a tiempo o confirmar la cita. | | |
| REQ-05 | Cierre Automático de Citas No Confirmadas | Sistema | Sistema |
|        | El sistema cuenta con una funcionalidad para el cierre automático de citas no confirmadas. Se configura un tiempo de espera específico y, al transcurrir dicho tiempo, el sistema verifica automáticamente el estado de la cita. En caso de no confirmación por parte del cliente, la cita se cierra automáticamente y el turno se libera para disponibilidad inmediata. | | |
| REQ-06 | Registro de Servicios Prestados | Empleado | Empleados |
|        | Los empleados inician sesión en la plataforma y seleccionan "Registrar Servicio". Se presenta un formulario para ingresar detalles como cliente atendido, tipo de servicio y duración. Después de completar el formulario, el empleado confirma el registro del servicio prestado. | | |
| REQ-07 | Generación de Informe de Servicios Más Utilizados | Sistema | Administrador del Sistema |
|        | El administrador accede al panel de control y selecciona "Informe de Servicios". El sistema presenta estadísticas que muestran los servicios más utilizados, segmentados por sede. Proporciona información valiosa para entender la demanda de servicios en cada ubicación y mejorar la oferta de servicios. | | |
| REQ-08 | Calcular Tiempo Promedio de Atención | Sistema | Administrador del Sistema |
|        | El administrador accede al panel de control y selecciona "Calcular Tiempo Promedio de Atención". Se analizan los registros de tiempo de atención por servicio, se calcula el tiempo promedio de atención para cada servicio y se muestra en el panel de control. | | |
| REQ-09 | | Sistema | Administrador del Sistema |
|        | El sistema analizará los registros de citas atendidas por cada empleado, identificando al empleado con el mayor número de citas atendidas. Los resultados de esta identificación serán mostrados en el panel de control para proporcionar al administrador una visión clara del rendimiento de los empleados. | | |
| REQ-10 | | Sistema | Administrador del Sistema |
|        | El sistema analizará los registros de citas atendidas por cada empleado, identificando al empleado con el menor número de citas atendidas. Los resultados de esta identificación serán mostrados en el panel de control para proporcionar al administrador una visión clara del rendimiento de los empleados. | | |
| REQ-11 | | Empleado | Empleados |
|        | Los empleados iniciarán sesión en la plataforma y podrán ver la lista de citas asignadas. Seleccionarán la opción "Cerrar Cita" después de atender al cliente y confirmarán el cierre de la cita para actualizar el estado en el sistema | | |
| REQ-12 | | Sistema | Cliente |
|        | El sistema enviará automáticamente notificaciones a los clientes al cerrar una cita. Estas notificaciones contendrán detalles sobre la cita cerrada y las acciones a seguir, garantizando que los clientes reciban la notificación por correo electrónico de manera oportuna. | | |
| REQ-13 | | Sistema | Sistema |
|        | Al ingresar información de contacto, el sistema aplicará validación de formato para campos de correo y teléfono, mostrando mensajes de error si los formatos no cumplen con los requisitos establecidos. | | |
| REQ-14 | | Sistema | Sistema |
|        | El sistema validará que las fechas y horarios seleccionados estén dentro del horario operativo de la sede, mostrando mensajes de error si la selección está fuera del horario establecido. | | |
| REQ-15 | | Sistema | Administrador del Sistema |
|        | El sistema permitirá al administrador acceder al panel de control, donde se visualizarán estadísticas como servicios más utilizados, tiempo promedio de atención, entre otros. | | |
