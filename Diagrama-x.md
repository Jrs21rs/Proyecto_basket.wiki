### Menú Lateral
## Ejemplo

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

## Flujo 

| Actor | Sistema|
| -----| ---- |
| El usuario abre la aplicación y accede al menú lateral. | El sistema muestra el menú lateral con los 4 botones de navegación: Página principal, Listado de alumnos, Mensualidades pagadas/pendientes, Eventos próximos. |
| El usuario selecciona un botón del menú (ej. Listado de alumnos). | El sistema carga la sección correspondiente (Listado de alumnos) en el lado derecho de la pantalla, sin ocultar el menú lateral.  |
|El usuario interactúa con la nueva sección. | El sistema procesa las interacciones (filtrar, ver, editar, etc.) manteniendo el menú lateral visible para permitir una nueva navegación. |



## Excepciones

| Paso | Solución|
| -----| ---- |
| El botón seleccionado no carga la página correspondiente. |Mostrar un mensaje de error indicando que no se puede cargar el contenido, e intentar nuevamente después de recargar el menú. |
|El menú lateral no se muestra o aparece vacío. | Recargar el sistema y verificar la correcta carga de los botones de navegación.|


### Pantalla principal
## 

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

## Flujo 

| Actor | Sistema|
| -----| ---- |
| El usuario accede a la pantalla principal del sistema. | El sistema carga y muestra en la pantalla principal las estadísticas clave, incluyendo la cantidad de alumnos inscritos, el estado de las mensualidades pagadas/pendientes, y un resumen de los próximos eventos.  |
| El usuario revisa la información en pantalla. | El sistema actualiza automáticamente los datos en tiempo real o cuando se realizan modificaciones en otras secciones del sistema. |
|El usuario puede acceder a más detalles haciendo clic en las estadísticas (opcional).|El sistema redirige a la sección correspondiente si el usuario hace clic para obtener más información (ej. Listado de alumnos o mensualidades).|


## Excepciones

| Paso | Solución|
| -----| ---- |
| Las estadísticas no se cargan correctamente. |Las estadísticas no se cargan correctamente. |
|Las estadísticas no se actualizan en tiempo real.| Permitir al usuario refrescar manualmente la pantalla o implementar un temporizador para forzar la actualización.|

### Listado de Alumnos
## 

| Campo| Información|
| -----| ---- |
| Autor | @Leidy&Jesus |
| Nombre | Visualizar y filtrar listado de alumnos inscritos|
| Descripción | Crear un apartado donde se muestre el listado de alumnos inscritos, mostrando datos clave como documento, nombres, edad, número de contacto, nombres del responsable y número de contacto del responsable. Este listado permitirá filtrar alumnos por documento, edad y/o nombre. |
| Datos salida| Listado de alumnos con información personal, incluyendo filtros por documento, edad y nombre  |
| Actor | Usuario del sistema|
| Requerimiento  base  | RQ-03 |
| Precondiciones  | El usuario debe tener permisos para acceder al listado de alumnos. |
| Postcondiciones | El usuario visualizará el listado de alumnos con la información correspondiente y podrá filtrar por los criterios seleccionados. |
| Mockup| < < Imagen de referencia > > |

## Flujo 

| Actor | Sistema|
| -----| ---- |
| El usuario selecciona la opción "Listado de Alumnos" en el menú lateral. | El sistema carga y muestra en el lado derecho de la ventana el listado de todos los alumnos inscritos, mostrando los datos de cada alumno: documento, nombres, edad, número de contacto, nombres del responsable, y número de contacto del responsable. |
|El usuario utiliza la barra de búsqueda para ingresar un criterio de filtrado (por ejemplo, documento, edad o nombre). | El sistema aplica el filtro y muestra únicamente los alumnos que coincidan con el criterio ingresado. |
|El usuario puede interactuar con la lista, viendo los detalles de cada alumno o seleccionando uno para edición (opcional).|El sistema muestra la información completa del alumno seleccionado o permite la edición de los datos.|


## Excepciones

| Paso | Solución|
| -----| ---- |
| El listado de alumnos no se carga. |Mostrar un mensaje de error y recargar los datos desde la base de datos. |
|El filtro no arroja resultados. |Mostrar un mensaje indicando que no se encontraron coincidencias y ofrecer opciones de ajuste en el filtro.|

### Menú Principal
## 

| Campo| Información|
| -----| ---- |
| Autor | @Leidy&Jesus |
| Nombre | < < Nombre corto con verbo en infinitivo > > |
| Descripción | < < Detalle > > |
| Datos salida| < < Listado o N/A > >  |
| Actor | < < rol que ejecuta > >|
| Requerimiento  base  | RQ-01 |
| Precondiciones  | < < Listado o N/A > > |
| Postcondiciones | < < Listado o N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo 

| Actor | Sistema|
| -----| ---- |
| < < #. Acción realizada por el actor > > |  |
| | < < Acción realizada por el sistema> >  |


## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |

### Menú Principal
## 

| Campo| Información|
| -----| ---- |
| Autor | @Leidy&Jesus |
| Nombre | < < Nombre corto con verbo en infinitivo > > |
| Descripción | < < Detalle > > |
| Datos salida| < < Listado o N/A > >  |
| Actor | < < rol que ejecuta > >|
| Requerimiento  base  | RQ-01 |
| Precondiciones  | < < Listado o N/A > > |
| Postcondiciones | < < Listado o N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo 

| Actor | Sistema|
| -----| ---- |
| < < #. Acción realizada por el actor > > |  |
| | < < Acción realizada por el sistema> >  |


## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |

### Menú Principal
## 

| Campo| Información|
| -----| ---- |
| Autor | @Leidy&Jesus |
| Nombre | < < Nombre corto con verbo en infinitivo > > |
| Descripción | < < Detalle > > |
| Datos salida| < < Listado o N/A > >  |
| Actor | < < rol que ejecuta > >|
| Requerimiento  base  | RQ-01 |
| Precondiciones  | < < Listado o N/A > > |
| Postcondiciones | < < Listado o N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo 

| Actor | Sistema|
| -----| ---- |
| < < #. Acción realizada por el actor > > |  |
| | < < Acción realizada por el sistema> >  |


## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |

### Menú Principal
## 

| Campo| Información|
| -----| ---- |
| Autor | @Leidy&Jesus |
| Nombre | < < Nombre corto con verbo en infinitivo > > |
| Descripción | < < Detalle > > |
| Datos salida| < < Listado o N/A > >  |
| Actor | < < rol que ejecuta > >|
| Requerimiento  base  | RQ-01 |
| Precondiciones  | < < Listado o N/A > > |
| Postcondiciones | < < Listado o N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo 

| Actor | Sistema|
| -----| ---- |
| < < #. Acción realizada por el actor > > |  |
| | < < Acción realizada por el sistema> >  |


## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |

### Menú Principal
## 

| Campo| Información|
| -----| ---- |
| Autor | @Leidy&Jesus |
| Nombre | < < Nombre corto con verbo en infinitivo > > |
| Descripción | < < Detalle > > |
| Datos salida| < < Listado o N/A > >  |
| Actor | < < rol que ejecuta > >|
| Requerimiento  base  | RQ-01 |
| Precondiciones  | < < Listado o N/A > > |
| Postcondiciones | < < Listado o N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo 

| Actor | Sistema|
| -----| ---- |
| < < #. Acción realizada por el actor > > |  |
| | < < Acción realizada por el sistema> >  |


## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |

### Menú Principal
## 

| Campo| Información|
| -----| ---- |
| Autor | @Leidy&Jesus |
| Nombre | < < Nombre corto con verbo en infinitivo > > |
| Descripción | < < Detalle > > |
| Datos salida| < < Listado o N/A > >  |
| Actor | < < rol que ejecuta > >|
| Requerimiento  base  | RQ-01 |
| Precondiciones  | < < Listado o N/A > > |
| Postcondiciones | < < Listado o N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo 

| Actor | Sistema|
| -----| ---- |
| < < #. Acción realizada por el actor > > |  |
| | < < Acción realizada por el sistema> >  |


## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |

### Menú Principal
## 

| Campo| Información|
| -----| ---- |
| Autor | @Leidy&Jesus |
| Nombre | < < Nombre corto con verbo en infinitivo > > |
| Descripción | < < Detalle > > |
| Datos salida| < < Listado o N/A > >  |
| Actor | < < rol que ejecuta > >|
| Requerimiento  base  | RQ-01 |
| Precondiciones  | < < Listado o N/A > > |
| Postcondiciones | < < Listado o N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo 

| Actor | Sistema|
| -----| ---- |
| < < #. Acción realizada por el actor > > |  |
| | < < Acción realizada por el sistema> >  |


## Excepciones

| Paso | Solución|
| -----| ---- |
| < < #. descripción del fallo > > |< < #. descripción de la solución > > |

