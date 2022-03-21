# Digital Booking - Certified Tech Dev - Proyecto Integrador

Proyecto final del primer año de estudio donde implementamos tecnologías de Front-End, Back-End, Base de Datos, Infraestructura y Testing para recrear una página de reservas de alojamientos. 
Nuestro objetivo es poner en práctica todo lo aprendido durante el año, tanto lo técnico como las soft skill. Además, poder experimentar una simulación de un ambiente real de trabajo.
Para ver la aplicación funcionando hacer click aquí 💻 

## Integrantes del equipo
### Nicole Gauillamon
27 años, vive en Buenos Aires, Argentina. Profesora superior de educación física e instructora de tae kwon-do. Actualmente dando clases de natación. 
Interesada por la industria IT debido a crecer rodeada por familia de programadores e iniciada en el área en el año 2020 con cursos de Python y de programación web.
Los roles desempeñados en el proyecto han sido:
Sprint 1: 
Frontend - Implementación template bloque buscador, evento de Header, implementación template general responsive.


Sprint 2: 
Infraestructura - Crear la infraestructura necesaria para alojar el sitio Crear una instancia de EC2 en AWS para el servicio web. Instalar el servidor web  Nginx. Instalar los paquetes necesarios para que la aplicación pueda funcionar Crear una instancia de RDS en AWS para alojar la base de datos. Crear la base de datos para almacenar los datos del sitio de reserva con MySQL. Crear tablas y relaciones en la base de datos, conectar la base de datos a la instancia de EC2. Crear un Bucket S3 para almacenar las imágenes de los productos. Almacenar las imágenes de los productos. Agregar las URLs a la base de datos.


Sprint 3: 
Backend y Base de datos - Crear la tabla “roles” en la base de datos. Crear la tabla de “usuarios” en la base de datos, crear relación “Uno a uno” con la tabla “roles”. Crear tabla de “reservas” en la base de datos, crear relación Muchos a Uno con la tabla “productos”, crear relación Muchos a Uno con la tabla “usuarios”. Mapear las tablas “rol“, “usuarios” y ”reservas” con clases de nuestro modelo. Crear la API de reservas con JPARepository, crear una nueva reserva de un producto, consultar reservas por id de producto.
Deploy manual en AWS.


Sprint 4: 
Infraestructura y ajustes - Deploy manual de la aplicación, crear url para acceder al sitio y ajustes en distintas áreas.

#### Tecnología
**Fortaleza**   
Front end  
🔵 🔵 ⚪  
Back end  
🔵 🔵 ⚪  
Infraestructura  
🔵 🔵 ⚪  
Testing / QA  
🔵 ⚪ ⚪  
Bases de datos  
🔵 🔵 ⚪

### Nadina Bajaroff 

27 años, vive en Rosario, Santa Fe, Argentina. Licenciada en Nutrición desde el año 2018. Se desempeña como coordinadora del departamento de Nutrición en una empresa de internación domiciliaria desde el año 2019. 
Siempre tuvo interés por la informática pero como usuaria de diferentes softwares, antes de comenzar la carrera de Certified Tech Developer no había tenido ningún acercamiento con la programación.
El primer bimestre de la carrera fue muy desafiante, puso a prueba su voluntad, compromiso y capacidad de adaptación.
A lo largo del proyecto ocupó diferentes roles, con mayor orientación a back end, bases de datos y front end:

Sprint 1: 
Back end - Estructurar el proyecto en capas. Crear API de categorías. 
Infraestructura: realizar el diagrama de red.

Sprint 2:
Back end - Crear las tablas características, imágenes, productos y ciudades. Mapear estas tablas con las entidades de la capa model. 
Front end - implementar el consumo de la API: listar todos los productos, categorías, ciudades y buscar producto por id para la página de detalle de producto.

Sprint 3: 
Front end - Conectar formularios de registro y de login con la API, si la respuesta es un status 200 guardar globalmente el token para ser usado cuando se reserve, permanecer logueado y aparecer en el header “Hola, [nombre usuario]”, si la respuesta es otro status diferente a 200 mostrar mensaje de “Lamentablemente no ha podido registrarse. Por favor intente más tarde”. Conectar botón de cerrar sesión a la API, borrar el token almacenado, desaparecer en el header “Hola, [nombre usuario]” y aparecer botones de iniciar sesión y registro. Implementar búsqueda con filtro de fechas, de ciudad o de fechas y ciudad en la página principal.

Sprint 4:
Back end - Crear los endpoints para modificar un producto y buscar un producto por id. Crear endpoint para buscar reservas por id de usuario. Crear atributo “favoritos” en usuario y los endpoints para poder listar todos los favoritos de un usuario, agregar un favorito y quitar un favorito. Crear los 3 tipos de políticas como atributos del producto.
Front end - Animación skeleton en la página principal. Implementar un input para buscar ciudades conectado a la API.

#### Tecnología
**Fortaleza**  
Front end  
🔵 🔵 ⚪  
Back end    
🔵 🔵 ⚪  
Infraestructura  
🔵 ⚪ ⚪  
Testing / QA  
🔵 ⚪ ⚪  
Bases de datos  
🔵 🔵 ⚪


### Virginia Mercado
Licenciada en administración con especialización en marketing. Trabaja freelance ofreciendo servicios integrales de administración, marketing tradicional y digital; y  diseño a distintas empresas nacionales e internacionales.
Comenzó la carrera de CTD sin conocimientos previos, con muchas expectativas. Durante el proyecto aprovechó la oportunidad para desempeñar tareas en todas las áreas, a continuación se detallan las mismas:
Sprint 1: 
Back end y Base de datos - Estructurar el proyecto en capas. Crear API de categorías y CRUD Categorías.


Sprint 2: 
Back end - Definición de relación ManyToMany entre producto y característica. Definición de relación ManyToOne entre categoría y producto.
Front end - Maquetado responsive bloque de fechas disponibles y botón de reserva. Adición de funcionalidades requeridas a calendario con visualización de disponibilidad.
Sprint 3: 
Testing: Implementación de test automatizados con selenium y Junit. Testing exploratorio y reporte de defectos del sprint.
Deploy manual en AWS.
Sprint 4: 
Frontend - Maquetado de página Creación de producto, conexión con API producto,  desarrollo de funcionalidades e incorporación de estilos.

#### Tecnología
**Fortaleza**   
Front end  
🔵 🔵 ⚪  
Back end  
🔵 🔵 ⚪  
Infraestructura  
🔵 🔵 ⚪  
Testing / QA  
🔵 🔵 ⚪  
Bases de datos  
🔵 🔵 ⚪


### Daniela Cuellar
Colombiana, 25 años, contadora pública. Se interesa por la tecnología y cómo ésta tiene un impacto en la sociedad. Al comenzar la carrera no tenía conocimientos sobre programación, por lo cual empezar en esta área fue un reto. 
Para el proyecto integrador estuvo principalmente en el área de testing y de frontend, realizando las siguientes labores.
Sprint 1: Planificación y ejecución de los tests, creación de queries en postman y test unitarios.

Sprint 2: Implementación de test automatizados con selenium y Junit. Testing exploratorio y reporte de defectos.
Sprint 3: Creación de vista de reservas, ajuste de diseño de calendario y popup de confirmación o de error.

Sprint 4: Reporte de testing, automatización de nuevas funcionalidades y regresión.
#### Tecnología
**Fortaleza**  
Front end  
🔵 🔵 ⚪  
Back end  
🔵 ⚪ ⚪  
Infraestructura  
🔵 ⚪ ⚪  
Testing / QA  
🔵 🔵 🔵  
Bases de datos  
🔵 🔵 ⚪


### Zoe Bussola
De Buenos Aires, Argentina. Siempre le gustó la informática y estudió cosas relacionadas con Desarrollo Web como cursos de front-end, y full stack con PHP. Durante el proyecto trabajó principalmente en las siguientes tareas:
Sprint 1: 
Frontend - Implementación template de formularios, template y renderizado de cards de categoría y productos,validaciones de campos de los formularios, input calendario.


Sprint 2: 
Frontend y Backend - Template y renderizado de página de detalle de producto, funcionalidad de compartir en redes sociales, diseño de entidades

Sprint 3: 
Backend - Incorporación de Spring Security para la realización de token de usuario y restricción de endpoints


Sprint 4: 
Frontend y Backend - Template y funcionalidades de paginas de “mis reservas”, “mis favoritos”, listar y modificar productos, páginas y formularios, restricciones según rol de usuarios
#### Tecnología
**Fortaleza**  
Front end  
🔵 🔵 🔵  
Back end  
🔵 🔵 🔵  
Infraestructura  
🔵 ⚪ ⚪  
Testing / QA  
🔵 🔵 ⚪  
Bases de datos  
🔵 🔵 ⚪


## Metodología de trabajo

A lo largo del proyecto se implementó la metodología ágil Scrum, se celebraron todas las ceremonias que propone esta forma de trabajo. Se decidió como grupo elegir en cada sprint una integrante para ocupar el rol de Scrum Master, facilitando la comunicación hacia el exterior con los Tech Leads y Product Owner.
En cada sprint las integrantes rotaron en cuanto a las áreas donde se desempeñaron, intentando que cada una tenga contacto con todos los roles propuestos para el equipo (back end, front end, bases de datos, infraestructura y testing). En cuanto a la designación de las tareas, se decidió que la mejor forma era que cada una eligiera cuáles tomar, fomentando la autonomía y el compromiso con las responsabilidades asignadas.
Además se utilizó la estrategia de trabajar en duplas, mejorando el trabajo en equipo, estimulando la confianza de cada integrante ya que contaba continuamente con el apoyo y la colaboración de su par.


## Bitácora del proyecto
Desde el primer día se sintió un ambiente de confianza, tranquilidad y compañerismo. El inicio de cada sprint siempre se mostraba desafiante, con muchas tareas a realizar, algunas desconocidas para el equipo. En el planificación se priorizaron las tareas obligatorias, y una vez cumplidas, se asignaban las electivas.
Al finalizar cada sprint el equipo pudo finalizar todas las tareas asignadas, tanto obligatorias como electivas. Adicionalmente, en algunos sprints se agregaron tareas según el criterio del equipo de trabajo.
Como fortalezas y debilidades podemos destacar:


### Fortalezas del equipo
Comunicación efectiva
Resolución de conflictos
Escucha activa
Trabajo en equipo
Toma de decisiones
Compromiso individual y grupal

### Debilidades del equipo
Constante rotación de roles según requerimientos del proyecto
Inexperiencia en medidas preventivas de seguridad en servicios cloud


## Tecnologías utilizadas
### **Front-End** 
- HTML5 - Para el maquetado
- CSS3 - Implementar estilos
- Javascript Puro - Usado para las funcionalidades

Librerías utilizadas:
- Jquery
- DateRangePicker
- DatePick

### **Back-End**
- Java
- Spring 
- Spring Data JPA

### Bases de datos
MySQL 

### Infraestructura
AWS
EC2
Servidor Nginx
Base de datos RDS con MySQL
Bucket S3

### Testing
Selenium
Junit
Postman
Instructivo para que quien desea clonar y levantar su proyecto, sepa paso a paso cómo hacerlo

## Documentación técnica del proyecto
### Ambiente de desarrollo
IntelliJ
Visual Studio Code
Base de datos
MySQL Workbench 

### Componentes y diagramas de la aplicación
 Lucidchart

### [Diagrama de red](https://drive.google.com/file/d/1qcGUwoE1Heg9qZFcICMmSqyfHj5na6J8/view)

## [Guía de infraestructura](https://docs.google.com/document/d/1crosqjpkewYFWXeJcFF3GrDuGrLNieiCC7vIUcqNAmg/edit?usp=sharing)
Se creó una instancia EC2 de AWS que utiliza el servidor Nginx para el deploy del frontend y el backend
Se creó una base de datos RDS con MySQL
Se creó un bucket S3 para alojar imágenes
URL para acceder al sitio: http://ec2-54-87-12-130.compute-1.amazonaws.com/

### **Testing**
- Selenium 
- Instructivo para que quien desean clonar y levantar su proyecto, sepa paso a paso cómo hacerlo

_Se realizan pruebas unitarias en la sección testing teniendo en cuenta el CRUD de cada entidad.
Para el testing exploratorio, se tienen en cuenta caminos alternos y la perspectiva del usuario final y se realiza la actualización del excel de todos los casos de pruebas implementados al igual que los defectos detectados por sprint._

[Planilla de casos de prueba y defectos](https://docs.google.com/spreadsheets/d/1Mvng11v88YwsaWPYzH-aaFvEQvSkCUOg/edit?usp=sharing&ouid=100841053948482273357&rtpof=true&sd=true)  
[Testing Exploratorio](https://docs.google.com/presentation/d/1oqRWRZ_gTioWJPpzdYnKBPaHBc46IDk3/edit?usp=sharing&ouid=100841053948482273357&rtpof=true&sd=true)  
[Reporte de defectos](https://docs.google.com/spreadsheets/d/1_u-T4uQzetErefkicg4TgO7H_0F49i0Avy1LTRAhbGk/edit?usp=sharing)  
[Reporte final testing](https://docs.google.com/document/d/12dAi4TEHz5JZ62LZTofpxCr--D1iYmvF/edit?usp=sharing&ouid=100841053948482273357&rtpof=true&sd=true)


### **Para ver la aplicación funcionando hacer [click aquí](http://ec2-54-87-12-130.compute-1.amazonaws.com/)** 💻 

 [Presentación final](https://docs.google.com/presentation/d/1KSuy2z797Krwmyx1-TiIOBY1bU5ucUnQh1qalRqkjIs/edit?usp=sharing)

## Versionado 📌
Usamos [GitLab](https://gitlab.com/proyecto-integrador-0321/camada-1/grupo-2/) para el versionado (privado)