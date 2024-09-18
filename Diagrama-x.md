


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

