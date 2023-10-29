# Sprint 2 - TESTING: 

## 1 - un video donde muestren de manera rápida (1 minuto) como aplicaron Accesibilidad en su proyecto 


## 2 - Automatizar con Selenium IDE el siguiente material publicado Material 3 de estudio obligatorio Eje Temático N° 1 (Archivo .side)

[Automatización Selenium en documentación de nuestro proyecto](https://github.com/jnramos24/ToDoOk/blob/main/documentacion/TESTING%20-%20grupo%2032%20ToDoOk%20.side)

# Sprint 1 - TESTING: 

## Casos de prueba

* Planificar 3 casos de prueba para la app a desarrollar en el proyecto, de acuerdo a lo sugerido en Documento con Pautas para desarrollo del proyecto.

Se plantea la siguiente estructura de tabla en código Marckdown para realizar el registro de los 3 casos de prueba

| ID | Objetivo | Prioridad | Trazabilidad | Precondiciones | Entradas | Resultados Esperados | Resultados Reales |
|----|----------|-----------|--------------|----------------|----------|-----------------------|-------------------|
| CP1  | Validar Login  | 1     | 1.Completar campos  Usuario: PerezLuis<br>Contraseña: 123789<br>2.Presionar botón Log In | Estar registrado en la app     | Nombre y Apellido: Luis Perez<br>E-mail: luisperez@email.com<br>Usuario: PerezLuis<br>Contraseña: 123789          |  Se debería ver el home así como el menú para operar correctamente la app. | ResultadoReal1     |               
| CP2  | Verificar que un usuario pueda crear una nueva tarea de manera efectiva.     | 1     | 1.Abrir la aplicación.<br> 2.Seleccionar la opción para crear una nueva tarea.<br> 3.Completar los detalles de la tarea (nombre, fecha límite, prioridad, etc.).<br> 4.Guardar la tarea.      | La aplicación debe estar abierta y funcional. El usuario debe estar registrado.     | Detalles de la tarea (descripción, fecha de vencimiento, prioridad, etc.). | La nueva tarea debe ser creada y añadida a la lista de tareas.           | La tarea fue creada y añadida correctamente.   |
| CP3  | Ingresar a la app con datos inválidos | 1      | 1.Completar campos Username y Password con datos inválidos o no registrados previamente.<br>2.Presionar botón Log In | No estar registrado en la app     | Username y Password inválido | Visualizar un mensaje que alerte al ingresar datos inválidos   | ResultadoReal3   |


# Otros casos de prueba más

| ID | Objetivo | Prioridad | Trazabilidad | Precondiciones | Entradas | Resultados Esperados | Resultados Reales |
|----|----------|-----------|--------------|----------------|----------|-----------------------|-------------------|
| CP4  | Ingresar a la App sin datos de entrada. Validar Login  | 4     | 1.Dejar los campos  Username y Password vacios, sin valor.<br>2.Presionar botón Log In | Estar registrado en la app     |   Username y Password sin valor |  Visualizar un mensaje que detalle que los campos deben tener valor. | ResultadoReal4     | 
| CP5  | Ingresar a la App sólo con usuario. Validar Login  | 5     | 1.Completar el campo Username y dejar el campo Password sin valor.<br>2.Presionar botón Log In | Estar registrado en la app     |   Username con valor y Password sin valor |  Visualizar un mensaje que detalle que el campo Password debe tener un valor. | ResultadoReal5     |
| CP6  | Ingresar a la App sólo con contraseña. Validar Login  | 5     | 1.Completar el campo Password y dejar el campo Username sin valor.<br>2.Presionar botón Log In | Estar registrado en la app     |   Password con valor y Username sin valor |  Visualizar un mensaje que detalle que el campo Username debe tener un valor. | ResultadoReal6     | 