## Documentación para prueba de concepto

**Caso de uso testigo:** Usuario loggeado dona un libro.
![Diagrama de arquitectura](https://i.imgur.com/uRU1rcX.png)

**Paso 1:** un usuario loggeado presiona el boton donar un libro. Se realiza una peticion al seridor web.

**Paso 2:** Se ejecuta la accion new del controller BooksController.

**Paso 3:** Se renderiza la vista new en pantalla.

**Paso 4:** El usuario completa el campo isbn y presiona enviar. Se ejecuta la accion create de BooksController, guardando el libro creado con los datos obtenidos en la base de datos.

**Paso 5:** Se renderiza la vista show mostrando el libro disponible para ser prestado.

## Arquitectura
![Arquitectura de rails](https://adrianmejia.com/images/rails_arch.png)
Esta aplicacion utiliza la arquitectura de Ruby on Rails, la cual aplica el patron MVC (Model-View-Controller), siendo Model la logica de negocio, View el diseño visual, y Controller lo que maneja el flujo de la aplicacion.

**Model**

La capa de Modelo(Model) contiene la logica de la aplicacion, y las reglas para manipular los datos. En Ruby on Rails, los modelos son utilizados para la interaccion con sus correspondientes elementos en la base de datos. Estos representan la informacion en la base, y aplican las validaciones necesarias.

**View**

La capa de Vistas(Views) es el front-end de la aplicacion, representando la interfaz de usuario. En Ruby on rails, las vistas son archivos HTML con codigo Ruby embebido. Este codigo es simple, y es unicamente utilizado para mostrar datos al usuario. 
Las vistas pueden ser creadas en varios formatos, incluyendo HTML, PDF, XML, RSS, y mas.

**Controller**

Los Controladores(Controllers) interactuan con la capa de Modelo y Vista. Las peticiones que llegan de los exploradores web son procesadas por los Controladores, los cuales toman los datos de los modelos y se los pasan a las vistas para que los presenten.

**Componentes**

   * Action Pack
       * Action Controller
       * Action Dispatch
       * Action View
   * Action Mailer
   * Active Model
   * Active Record
   * Active Resource
   * Active Support
   * Railties

**Para mas informacion** sobre la arquitectura visitar la pagina oficial de [Ruby on Rails](https://guides.rubyonrails.org/v3.2/getting_started.html#the-mvc-architecture)