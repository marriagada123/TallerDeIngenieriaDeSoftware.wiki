# 1. Introducción  
 
Este documento es una Especificación de Requisitos Software (ERS) para la plataforma de inventario, registro (tanto como de clientes y finanzas) y calendarización de la empresa “Cortinajes Elgueta”. Todo su contenido será elaborado en colaboración con los responsables del proyecto. Esta especificación se ha estructurado inspirándose en las directrices dadas por el estándar “IEEE Recommended Practice for Software Requirements Specification ANSI/IEEE 830 1998”.  
 
## 1.1 Propósito  
 
El objetivo de la especificación es definir de manera clara y precisa todas las funcionalidades y restricciones de la plataforma que se desea elaborar y dar solución al problema propuesto por la empresa de “Cortinajes Elgueta”.  Esta especificación está sujeta a revisiones por el administrador de la empresa, que se recogerán por medio de sucesivas versiones del documento, hasta alcanzar su aprobación por parte de él y de sus trabajadores. Una vez aprobado servirá de base al equipo de desarrollo para la construcción del nuevo sistema. 
 
## 1.2 Ámbito del Sistema  
 
El motivo que impulsa el desarrollo de este sistema es la pequeña falta de una estructuración tanto a nivel administrativo como por el área de venta , ya que en los días de hoy que va avanzando cada vez más rápido la tecnología y el uso de ciertos recursos favorecen bastante a las labores del día a día por lo que si no se mantiene un registro de ciertos clientes o datos que son de suma importancia bastante información quedaría quizás perdida y no se podría optimizar el servicio que uno entrega sin datos verídicos ni estadísticos. 
 
## 1.3 Definiciones, Acrónimos y Abreviaturas  
 
## 1.3.1 Definiciones  Usuario Trabajador de Cortinajes Elgueta Empresa Empresa que por medio de un representante ofrece venta de cortinajes Cliente Persona externa a la empresa que necesita un pedido referente al área de cortinajes 
 
## 1.3.2 Acrónimos  
 
ERS Especificación de Requisitos de Software 
 
## 1.4 Referencias  
 
[1] IEEE Recommended Practice for Software Requirements Specification. ANSI/IEEE std. 830, 1998.  
 
[2] Sommerville, Ian. Ingenieria de Software. 5 edición.  
 
## 1.5 Visión General del Documento  
 
Este documento consta de tres secciones. Esta sección es la Introducción y proporciona una visión general de la ERS. En la segunda sección se da una descripción general de la plataforma, con el fin de conocer las principales tareas que debe realizar, los datos asociados y los factores, restricciones, supuestos y dependencias que afectan al desarrollo, sin entrar en 
excesivos detalles. En la sección 3 se definen detalladamente los requisitos que debe satisfacer el sistema.  
 
 
 
2. Descripción General  
 
En esta sección se presenta una descripción a alto nivel del sistema. Presentaremos las problemáticas a las que debemos dar soporte, además de todas las funciones que debe tener nuestra aplicación web, como utilizaremos la información proporcionada, las restricciones y otros factores que influenciarán el desarrollo del Software Final.   2.1 Perspectiva del Producto  
 
El sistema será una aplicación web independiente, que puede ser montada en un servidor de aplicaciones web, la cual tendría como dirección de la plataforma cortinajelegueta.cl que al ingresar se pueda efectuar el login de usuario   2.2 Funciones del Sistema  
 
En términos generales, La plataforma deberá hacer las siguientes acciones: 
 
2.2.1 Punto venta o Punto administrativo 
 
La interfaz iniciara con un “login” dependiendo si el usuario realizara punto de venta (solicitudes de pedidos, ver stock en bodega y ver visualización en el calendario) o si estará en punto administrativo en el cual se le asigna las mismas funciones añadiendo la modificación en la bodega, editado de pedidos en el calendario y datos económicos de la empresa (ingresos, ventas, etc.). Esto lo hará por medio de un usuario y contraseña que se le asigna para cada uno de los usuarios de la plataforma. 
 
2.2.2 Seleccionar Material a utilizar  
 
Hay casos en que el usuario o cliente al cual nosotros queremos ofrecerles nuestros productos no tiene un amplio conocimiento de la variedad de tipo de material o de diseños de estos, por lo que a través de una interfaz didáctica se le mostrara el listado de productos disponible para así lograr una mejor visualización de cómo quedaría finalizado lo que nos solicita.   2.2.3 Registrar Cliente y Pedido 
 
Cuando el cliente necesite adquirir algún material o cortina en este caso se le solicitara los datos necesarios para poder así llevar un registro más detallado de usuarios a los cuales Cortinaje Elgueta les brinda su ayuda. Estos datos serán: • Nombre • Rut • Tipo de Material  
• Fecha de solicitud  • Fecha de entrega (Aproximada) 
 
Y entregara el valor total de la realización de su pedido 
 
La ventaja de almacenar esta información es que cuando el usuario vuelva a utilizar la plataforma, ya estarán sus datos almacenados y sólo con ingresar su Rut se desplegará su información. 
 
2.2.4 Generar datos estadísticos 
 
Cuando el usuario quiere ver datos estadísticos relevantes para su empresa deberá estar “logeado” en el modo punto administrativo y deberá seleccionar el rango de fechas para obtener esos datos y graficarlos  • Gráfico circular, barra o dispersión  • Gráfico semana, meses o años 
 
2.2.5 Revisar stock 
 
Si el usuario tiene duda sobre un material está disponible o se agotó en bodega podrá buscar la cantidad de las que hay solo ingresando el nombre que tiene asignado dicho material. • Resultado stock 
 
2.3 Características de los Usuarios  
 
 La plataforma está dirigida a todo público el cual necesite confecciones de cortinas, estor y/o roler. 
 
 
2.4 Restricciones  
 
En cuanto a las restricciones Hardware/Software, la empresa exige que el sistema funcione bajo el paradigma cliente/servidor. Para que por medio de este paradigma se asegure seguridad en los datos. También se requiere una base de datos encriptada para evitar que una tercera persona pueda acceder a datos de login, contraseñas, etc. 
 
3. Requisitos Específicos  
 
3.1 Requisitos Funcionales  
 
 
3.1.1 Login Administrativo o de venta 
 
Req(01) la plataforma deberá revisar la base de datos donde se almacena el usuario y la contraseña para estar en modo administrativo o modo venta  Req(02) Deberá tener distintas funciones respecto al como que se escoja  
 
 

 
 
3.1.2 Seleccionar tipo de material:  
 
Req(01) La plataforma debe dar la opción a la persona que ingresa ver el listado de tipos de material que se utilizan y su previsualización de cada una respectivamente Req(02). Para navegar dentro del menú de selección de tipo de material se deben incluir una barra la cual movilice la visualización del primer material hasta el último y regresar o avanzar sin problemas  
 
 
3.1.3 Registro de usuario 
 
Req(01) La plataforma deberá poder ingresar los datos de forma correcta del cliente y almacenarlos en la base de datos 
 
Req(02) Deberá también generar el valor del pedido y salir la fecha del pedido 
 
3.1.4 Cliente Registrado 
 
Req(01) Se deberá poder buscar en la base de datos con nombre o Rut el cliente y si tiene un pedido pendiente de entrega 
 
3.1.5 Buscador bodega 
 
Req(01) En la plataforma se deberá poder revisar si hay stock o no de un cierto tipo de material 
 
3.1.6 Generador de gráficos y estadísticas 
 
Req(01) La plataforma en modo administrativo (finanzas) deberá dar la opción de generar gráficos seleccionando cierto rango de fechas y dependiendo si son ingresos,ventas,etc. 
 
3.2 Requisitos de Interfaces Externos  
 
3.2.1 Interfaces de Usuario  
 
El usuario tendrá que tener un ordenador con dispositivos de entrada (mouse y teclado) y dispositivos de salida (pantalla). La plataforma de punto de venta y punto administrativo debe ser amigable y auto explicativa, de modo que cualquier persona sin instrucción o capacitación pueda registrar el cliente y calendarizar el pedido. Lo deseable sería que un usuario nuevo se habitúe al sistema en una o dos horas.  
 
La figura 1 y 2 muestran, como primera versión, mockups de la interfaz registro de cliente y en caso de que el usuario este registrado seleccionar la fecha de su entrega de pedido 
 

 
 
  Figura 1: Registro cliente y generar valor de pedido 
 
 
 
  Figura 2: Ingresar rut o nombre genera tabla de entrega y fecha 
 
3.2.2 Interfaces Hardware  
 
 Solo requeriremos un ordenador o teléfono conectado a internet, que sea capaz de visualizar una página web PHP. 
 
 
 
 
3.2.2 Interfaces Software  
 
A continuación, se mostrarán 6 mockups que son una idea de lo que se realizará: 
 
 
   Figura 3: Login usuario(trabajador) 
 
 
 
   Figura 4: Interfaz didáctica tipos de material cortina 
 

 
   Figura 5:  Registro cliente y generar valor pedido 
 
 
   Figura 6: Verificar stock en Bodega 

 
   Figura 7: Buscador de cliente y fecha de entrega  
 
 
   Figura 8: Estadística de finanzas 
 
3.2.3 Interfaces de Comunicación  
 
El usuario tendrá que tener una conexión a internet para poder acceder al navegador y éste al servidor donde estará alojada la plataforma. 
 
 
 
3.3 Requisitos de Rendimiento  
 
La aplicación deberá soportar la visualización de los datos solamente ya que como es por ahora un usuario no habría problemas con temas de solicitud de datos de forma simultánea. 
 
3.4 Requisitos de Desarrollo  
 
El ciclo de vida elegido para desarrollar el producto será el de prototipo evolutivo, de manera que se puedan incorporar fácilmente cambios y nuevas funciones. 
 
3.5 Requisitos Tecnológicos  
 
 La plataforma será una aplicación web, la cual será desarrollada con las siguientes tecnologías y framework de desarrollo backend : ● SQL (Structured Query Language): Lenguaje especifico que nos da acceso a un sistema de gestión de base de datos relacionales, que permite especificar operaciones sobre las bases de datos, que por medio de consultas se puede de forma sensilla recuperar información, así como también hacer cambios en ella.   ● PHP: Es un lenguaje de programación del lado del servidor, diseñado para desarrollo web y contenido dinámico, la ventaja es que puede integrar directamente html, si trabajásemos con html solo nos podemos limitar a desplegar la información con este lenguaje, pero al trabajar con php tenemos la funcionalidad de php y además añadimos los paradigmas de programación de un lenguaje completo como lo es php.    ● Bootstramp: Es un framework de código abierto para el diseño de aplicaciones web, contiene plantillas de siseño, botones, menus de navegación, basado en HTML y CSS, así como extenciones en JavaScript. Lo importante es que nos permite crear páginas web responsivas, utilizables en distintos ordenadores y dispositivos móviles. 
 
3.6 Atributos  
 
Cuando creamos un perfil, o, dicho de otra forma, una persona se registra tomamos sus datos como Nombre, Rut y algunos datos referentes al pedido, pero visto como atributos, todos los usuarios tendrán los mismos atributos, solo serán diferenciados los que están registrados con los que no  
 