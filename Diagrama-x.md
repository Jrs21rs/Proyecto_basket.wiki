
## Actualizar datos de alumno

| Campo| Información|
| -----| ---- |
| Autor | @Leidy & Jesús |
| Nombre | Actualizar datos |
| Descripción | Permitir la actualización de los datos de un alumno al hacer doble clic en su documento de identificación dentro del listado. Se mostrará un formulario editable con la información actual del alumno, donde se podrá modificar su información personal, física y los datos del responsable. |
| Datos salida| Listado de alumnos actualizado  |
| Actor | Usuario|
| Requerimiento  base  | RQ-07 |
| Precondiciones  | Alumno registrado en el sistema. Usuario con acceso al sistema.|
| Postcondiciones | Los datos del alumno se actualizan correctamente en el sistema. El listado de alumnos muestra la información modificada |
| Mockup| < < Imagen de referencia > > |

### Flujo 

| Actor | Sistema|
| -----| ---- |
| 1. El usuario hace doble clic en el documento de identificación del alumno en el listado | |
| |  2. El sistema muestra un formulario con los datos actuales del alumno, incluyendo información personal, física y del responsable  |
| 3. El usuario edita los campos necesarios en el formulario | |
| | 4. El sistema valida la información ingresada y guarda los cambios en la base de datos |
| 5. El usuario confirma la actualización de los datos ||
| | 6. El sistema actualiza el listado de alumnos con la nueva información |

### Excepciones

| Paso | Solución|
| -----| ---- |
| No se encuentra el alumno en la base de datos |Mostrar un mensaje de error indicando que el alumno no existe |
|Los datos ingresados no son válidos |El sistema muestra un mensaje de error indicando los campos incorrectos y solicita corrección|

## Estado de mensualidades de alumnos

| Campo| Información|
| -----| ---- |
| Autor | @Leidy & Jesús |
| Nombre | Visualizar estado de mensualidades de alumnos |
| Descripción | Permitir la visualización de un listado que muestre el estado de las mensualidades pagadas o pendientes de los alumnos. El listado incluirá el documento de identificación, el nombre de cada alumno y el estado de pago de la mensualidad correspondiente. |
| Datos salida| Listado de alumnos con estado de pago de mensualidad  |
| Actor | Usuario |
| Requerimiento  base  | RQ-08 |
| Precondiciones  | Los alumnos deben estar registrados en el sistema. Las mensualidades deben estar registradas en la base de datos |
| Postcondiciones | Se muestra el listado de alumnos con el estado actualizado de sus mensualidades |
| Mockup| < < Imagen de referencia > > |

### Flujo 

| Actor | Sistema|
| -----| ---- |
| 1. El usuario solicita ver el estado de las mensualidades de los alumnos | | 
| | 2. El sistema recupera los datos de los alumnos y sus mensualidades de la base de datos  |
| 3. El usuario visualiza el listado con el documento de identificación, nombre del alumno y estado de pago de la mensualidad (pagado/pendiente) | | 
| | 4. El sistema muestra el listado con los datos recuperados, destacando el estado de pago de cada alumno |

### Excepciones

| Paso | Solución|
| -----| ---- |
| No hay datos de mensualidades en la base de datos |El sistema muestra un mensaje de que no hay información disponible sobre las mensualidades |
|Error en la carga del listado| El sistema muestra un mensaje de error e intenta recargar los datos o solicita al usuario que lo intente más tarde|

## Fechas de partidos y entrenamientos 

| Campo| Información|
| -----| ---- |
| Autor | @Leidy & Jesús |
| Nombre | Designar Eventos |
| Descripción | Permitir la designación de fechas de partidos y entrenamientos en un calendario, indicando lugar, fecha, duración, asistentes y detalles de la convocatoria o evento según se requiera. El sistema mostrará los eventos más cercanos a la fecha actual.|
| Datos salida| Listado de eventos programados (partidos/entrenamientos) |
| Actor | Usuario |
| Requerimiento  base  | RQ-09 |
| Precondiciones  | Los equipos y asistentes deben estar registrados en el sistema. Las instalaciones deben estar registradas con disponibilidad |
| Postcondiciones | El calendario se actualiza con la nueva información del evento. Los asistentes reciben notificación de la convocatoria  |
| Mockup| < < Imagen de referencia > > |

### Flujo 

| Actor | Sistema|
| -----| ---- |
| 1. El usuario selecciona una fecha en el calendario para designar un partido o entrenamiento| |
| | 2. El sistema muestra un formulario para ingresar los detalles del evento (lugar, fecha, duración, asistentes, etc.) |
| 3. El usuario completa los datos del evento y confirma la creación| |
| | 4. El sistema valida la información ingresada, guarda los datos del evento y actualiza el calendario|
| 5. El usuario revisa el calendario con los eventos próximos| | 
| | 6. El sistema muestra el evento en el calendario y envía notificaciones a los asistentes convocados|

### Excepciones

| Paso | Solución|
| -----| ---- |
|  La instalación seleccionada no está disponible| El sistema notifica la indisponibilidad de la instalación y sugiere otra fecha o lugar |
|Error al guardar el evento| El sistema muestra un mensaje de error y permite reintentar la operación|

