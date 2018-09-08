## Documentación para prueba de concepto

**Caso de uso testigo:** Usuario loggeado dona un libro.
![Diagrama de arquitectura](https://i.imgur.com/uRU1rcX.png)

**Paso 1:** un usuario loggeado presiona el boton donar un libro. Se realiza una peticion al seridor web.

**Paso 2:** Se ejecuta la accion new del controller BooksController.

**Paso 3:** Se renderiza la vista new en pantalla.

**Paso 4:** El usuario completa el campo isbn y presiona enviar. Se ejecuta la accion create de BooksController, guardando el libro creado con los datos obtenidos en la base de datos.

**Paso 5:** Se renderiza la vista show mostrando el libro disponible para ser prestado.