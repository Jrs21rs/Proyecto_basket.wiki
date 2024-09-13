## Menú Lateral

| Campo| Información|
| -----| ---- |
| Autor | @Leidy & Jesús |
| Nombre | Crear botones de navegación en menú lateral |
| Descripción | Crear un panel lateral con 4 botones para navegar entre los apartados: Página principal, Listado de alumnos, Mensualidades pagadas/pendientes, y Eventos próximos. El contenido del apartado seleccionado se desplegará en la parte derecha de la ventana sin ocultar el menú lateral. |
| Datos salida|  N/A |
| Actor | Usuario del sistema |
| Requerimiento  base  | RQ-01 |
| Precondiciones  | Usuario autenticado y con acceso a la interfaz del sistema. |
| Postcondiciones | El usuario visualizará la sección seleccionada sin recargar la página completa. |
| Mockup| Imagen de referencia |

### Flujo 

| Actor | Sistema|
| -----| ---- |
| 1. El usuario abre la aplicación y accede al menú lateral. |  | 
|  | 2. El sistema muestra el menú lateral con los 4 botones de navegación: Página principal, Listado de alumnos, Mensualidades pagadas/pendientes, Eventos próximos. |
|3. El usuario selecciona un botón del menú (ej. Listado de alumnos). | |
| | 4. El sistema carga la sección correspondiente (Listado de alumnos) en el lado derecho de la pantalla, sin ocultar el menú lateral.|
| 5. El usuario interactúa con la nueva sección.| |
| |6. El sistema procesa las interacciones (filtrar, ver, editar, etc.) manteniendo el menú lateral visible para permitir una nueva navegación.|

### Excepciones

| Paso | Solución|
| -----| ---- |
| El botón seleccionado no carga la página correspondiente. |Mostrar un mensaje de error indicando que no se puede cargar el contenido, e intentar nuevamente después de recargar el menú. |
|El menú lateral no se muestra o aparece vacío. | Recargar el sistema y verificar la correcta carga de los botones de navegación.|

## Pantalla principal

| Campo| Información|
| -----| ---- |
| Autor | @Leidy & Jesús |
| Nombre | Visualizar estadísticas clave en pantalla principal |
| Descripción | Crear una pantalla principal que muestre estadísticas clave, como la cantidad de alumnos inscritos, mensualidades pagadas/pendientes y próximos eventos, permitiendo al usuario del sistema obtener una visión rápida de los datos importantes.|
| Datos salida| Listado de estadísticas clave: cantidad de alumnos inscritos, mensualidades pagadas/pendientes, próximos eventos  |
| Actor | Usuario del sistema|
| Requerimiento  base  | RQ-02|
| Precondiciones  | El usuario debe estar autenticado en el sistema. |
| Postcondiciones | El usuario visualizará las estadísticas clave en la pantalla principal sin necesidad de navegar por otros apartados.  |
| Mockup| < < Imagen de referencia > > |

### Flujo 

| Actor | Sistema|
| -----| ---- |
| 1. El usuario accede a la pantalla principal del sistema. | |
| | 2. El sistema carga y muestra en la pantalla principal las estadísticas clave, incluyendo la cantidad de alumnos inscritos, el estado de las mensualidades pagadas/pendientes, y un resumen de los próximos eventos.  |
| 3. El usuario revisa la información en pantalla. | |
| | 4. El sistema actualiza automáticamente los datos en tiempo real o cuando se realizan modificaciones en otras secciones del sistema. |
| 5. El usuario puede acceder a más detalles haciendo clic en las estadísticas (opcional).| |
| | 6. El sistema redirige a la sección correspondiente si el usuario hace clic para obtener más información (ej. Listado de alumnos o mensualidades).|

### Excepciones

| Paso | Solución|
| -----| ---- |
| Las estadísticas no se cargan correctamente. |Las estadísticas no se cargan correctamente. |
|Las estadísticas no se actualizan en tiempo real.| Permitir al usuario refrescar manualmente la pantalla o implementar un temporizador para forzar la actualización.|

## Listado de Alumnos

| Campo| Información|
| -----| ---- |
| Autor | @Leidy & Jesús |
| Nombre | Visualizar y filtrar listado de alumnos inscritos|
| Descripción | Crear un apartado donde se muestre el listado de alumnos inscritos, mostrando datos clave como documento, nombres, edad, número de contacto, nombres del responsable y número de contacto del responsable. Este listado permitirá filtrar alumnos por documento, edad y/o nombre. |
| Datos salida| Listado de alumnos con información personal, incluyendo filtros por documento, edad y nombre  |
| Actor | Usuario del sistema|
| Requerimiento  base  | RQ-03 |
| Precondiciones  | El usuario debe tener permisos para acceder al listado de alumnos. |
| Postcondiciones | El usuario visualizará el listado de alumnos con la información correspondiente y podrá filtrar por los criterios seleccionados. |
| Mockup| < < Imagen de referencia > > |

### Flujo 

| Actor | Sistema|
| -----| ---- |
| 1. El usuario selecciona la opción "Listado de Alumnos" en el menú lateral. | |
| | 2. El sistema carga y muestra en el lado derecho de la ventana el listado de todos los alumnos inscritos, mostrando los datos de cada alumno: documento, nombres, edad, número de contacto, nombres del responsable, y número de contacto del responsable. |
| 3. El usuario utiliza la barra de búsqueda para ingresar un criterio de filtrado (por ejemplo, documento, edad o nombre). | |
| | 4. El sistema aplica el filtro y muestra únicamente los alumnos que coincidan con el criterio ingresado. |
| 5. El usuario puede interactuar con la lista, viendo los detalles de cada alumno o seleccionando uno para edición (opcional).| |
| | 6. El sistema muestra la información completa del alumno seleccionado o permite la edición de los datos.|

### Excepciones

| Paso | Solución|
| -----| ---- |
| El listado de alumnos no se carga. |Mostrar un mensaje de error y recargar los datos desde la base de datos. |
|El filtro no arroja resultados. |Mostrar un mensaje indicando que no se encontraron coincidencias y ofrecer opciones de ajuste en el filtro.|

## Alumno Nuevo

| Campo| Información|
| -----| ---- |
| Autor | @Leidy & Jesús |
| Nombre | Crear un alumno nuevo |
| Descripción | Al presionar el botón de "crear alumno", se desplegará una pantalla con un formulario para ingresar la información personal, física del alumno, y la información del responsable. Luego, se podrán definir las características de pago, como la fecha de pago, mes pagado, valor pagado y valores pendientes. |
| Datos salida| Registro del alumno con su información personal, física, del responsable y detalles de pago en la base de datos |
| Actor | Usuario del sistema |
| Requerimiento  base  | RQ-04 |
| Precondiciones  | El usuario debe tener permisos para crear nuevos alumnos en el sistema. |
| Postcondiciones | El alumno nuevo será registrado correctamente en el sistema, incluyendo su información personal, física, del responsable y detalles de pago. |
| Mockup| < < Imagen de referencia > > |

### Flujo 

| Actor | Sistema|
| -----| ---- |
| 1. El usuario presiona el botón "Crear alumno" en la interfaz. | | 
| | 2. El sistema despliega una pantalla con un formulario para ingresar la información personal del alumno: nombres completos, apellidos, tipo de documento, documento de identidad, teléfono, correo, dirección, barrio, y género. |
| 3. El usuario completa la información personal del alumno y procede a la siguiente sección.| |
| | 4. El sistema despliega la segunda parte del formulario para ingresar los datos físicos del alumno: altura, peso, edad, posición en el juego y una descripción del jugador. |
| 5. El usuario completa la información física y procede a la siguiente sección. | | 
| | 6. El sistema despliega la tercera parte del formulario para ingresar la información del responsable: nombres completos, apellidos, tipo de documento, documento de identidad, teléfono, correo, dirección, barrio, género, y parentesco con el alumno.|
| 7. El usuario completa los datos del responsable y procede a la sección final.| | 
| | 8. El sistema despliega un apartado para definir las características de pago: fecha de pago, mes pagado, valor pagado y valores pendientes.|
| 9. El usuario define las características de pago del alumno. | | 
| | 10. El sistema guarda la información del alumno, su responsable y sus características de pago en la base de datos, y actualiza el listado de alumnos. |

### Excepciones

| Paso | Solución|
| -----| ---- |
| El formulario no se despliega correctamente. |Mostrar un mensaje de error e intentar recargar el formulario. |
| El sistema no guarda correctamente la información del alumno. |Mostrar un mensaje de error indicando que no se pudo guardar, y permitir al usuario intentar de nuevo o contactar soporte técnico.|

## Características de pago

| Campo| Información|
| -----| ---- |
| Autor | @Leidy & Jesús |
| Nombre | Definir características de pago  |
| Descripción | Una vez completada la creación de un nuevo alumno, el sistema deberá permitir al usuario definir las características de pago, incluyendo la fecha de pago, el mes pagado, el valor pagado y los valores pendientes. |
| Datos salida| Registro de la características de pago del alumno en la base de datos |
| Actor | Usuario del sistema|
| Requerimiento  base  | RQ-05 |
| Precondiciones  | El alumno debe haber sido creado previamente con toda su información personal, física y del responsable. |
| Postcondiciones | El sistema guardará las características de pago definidas y actualizará el registro del alumno.  |
| Mockup| < < Imagen de referencia > > |

### Flujo 

| Actor | Sistema|
| -----| ---- |
|  1. El usuario completa el registro de un nuevo alumno. | |
| | 2. El sistema muestra una pantalla o sección para definir las características de pago del alumno.  |
| 3. El usuario ingresa la fecha de pago, el mes pagado, el valor pagado y los valores pendientes. | |
| | 4. El sistema valida los datos ingresados y verifica que sean consistentes. |
| 5. El usuario confirma los detalles de pago ingresados.| |
| | 6. El sistema guarda las características de pago en la base de datos, vinculándolas al registro del alumno.|
| | 7. El sistema notifica que las características de pago han sido registradas correctamente.| 
| | 8. El registro del alumno se actualiza con la información de pago y se muestra en la lista de alumnos.|

### Excepciones

| Paso | Solución|
| -----| ---- |
| El sistema no muestra la sección de características de pago. | Mostrar un mensaje de error e intentar recargar la sección de pago. |
|Los datos de pago ingresados no son válidos. |Mostrar un mensaje de error con detalles del dato inválido y permitir al usuario corregirlo.|
|El sistema no puede guardar las características de pago.| Mostrar un mensaje de error e indicar al usuario que intente guardar nuevamente.|

## Botón eliminación

| Campo| Información|
| -----| ---- |
| Autor | @Leidy & Jesús |
| Nombre | Eliminar alumno |
| Descripción | Al presionar el botón de "eliminar alumno", el sistema deberá desplegar un panel donde se solicite el documento de identificación del alumno a eliminar. Una vez ingresado, el sistema seleccionará el documento en la base de datos, mostrará la información asociada al alumno, y pedirá la confirmación para proceder con la eliminación. |
| Datos salida| Confirmación de eliminación del alumno o cancelación del proceso.  |
| Actor | Usuario del sistema|
| Requerimiento  base  | RQ-06 |
| Precondiciones  | El alumno debe existir en la base de datos. El usuario debe tener permisos para eliminar alumnos. |
| Postcondiciones | Si se confirma, el registro del alumno será eliminado de la base de datos. Si se cancela, el proceso de eliminación no continuará.  |
| Mockup| < < Imagen de referencia > > |

### Flujo 

| Actor | Sistema|
| -----| ---- |
| 1. El usuario presiona el botón "Eliminar alumno".| |
| | 2. El sistema despliega un panel donde solicita al usuario que ingrese el documento de identificación del alumno a eliminar. |
| 3. El usuario ingresa el documento del alumno y confirma la entrada. | |
| | 4. El sistema busca en la base de datos el documento ingresado y muestra la información asociada al alumno (nombre, edad, contacto, etc.). |
| 5. El usuario revisa la información y confirma si desea eliminar al alumno.| |
| | 6. El sistema solicita una segunda confirmación para proceder con la eliminación.|
| 7. El usuario confirma la eliminación del alumno.| |
| | 8. El sistema elimina el registro del alumno de la base de datos y actualiza el listado de alumnos.|
| | 9. El sistema notifica que el alumno ha sido eliminado correctamente.|

### Excepciones

| Paso | Solución|
| -----| ---- |
| El documento ingresado no corresponde a ningún alumno registrado.| Mostrar un mensaje de error indicando que no se encontró el alumno, e invitar al usuario a ingresar un documento válido o cancelar el proceso. |
|El sistema no puede eliminar el alumno de la base de datos.| Mostrar un mensaje de error indicando que no se pudo completar la eliminación, y ofrecer la opción de intentar nuevamente o contactar soporte.|

## Actualizar datos de alumno

| Campo| Información|
| -----| ---- |
| Autor | @Leidy & Jesús |
| Nombre | Actualizar datos |
| Descripción | Permitir la actualización de los datos de un alumno al hacer doble clic en su documento de identificación dentro del listado. Se mostrará un formulario editable con la información actual del alumno, donde se podrá modificar su información personal, física y los datos del responsable. |
| Datos salida| Listado de alumnos actualizado  |
| Actor | Usuario|
| Requerimiento  base  | RQ-07 |
| Precondiciones  | Alumno registrado en el sistema. El usuario autenticado con los permisos adecuados|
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
| 4. El sistema muestra el listado con los datos recuperados, destacando el estado de pago de cada alumno | |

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
| Precondiciones  |Los equipos y asistentes deben estar registrados en el sistema. Las instalaciones deben estar registradas con disponibilidad |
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

