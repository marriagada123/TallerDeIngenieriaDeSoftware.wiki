### 1. Introducción.

Cortinajes Elgueta es una empresa familiar que surge hace aproximadamente 26 años
principalmente por la necesidad de generar ganancias extras en el día a día. Poco a poco
se ha ido abriendo a la comunidad y hoy en día es una destacada tienda de confección de
cortinas.
El principal objetivo de la tienda, como su nombre lo dice, es la confección de un conjunto
variado de tipos de cortinas, además de las más comunes,hasta la confección de estor y
roller. También el personal se encarga de la instalación en caso de que esta sea requerida.
La empresa no registra ningún tipo de problema en su parte estructural ni organizacional,
sino que apunta a un mejor tipo de inventario de sus herramientas de trabajo, además de un
registro de clientes y una mejor visión de lo realizado en meses anteriores. Cabe decir que
tampoco se cuenta con un calendario de desarrollo, por lo que las fechas están limitadas a
los acuerdo de palabra entre ambas partes.
La empresa tiene dos tipos de ventas: la independiente y la que realiza a través de una
empresa externa llamada Chantilly, la que se encarga de la venta de telas y herramientas
para la confección.

### 2. Procesos de venta.

### 2.1 Chantilly

Como lo indicamos en un principio la empresa también genera ganancias al ser un
tipo ‘taller de confección’ de cortinas de Chantilly. Los clientes acuden a la tienda de
venta de telas y ésta contacta al encargado de nuestra empresa para gestionar la
confección. Chantilly facilita las telas y materiales necesarios para la realización de
las cortinas y luego se pone, en común acuerdo, si el cliente necesita además una
instalación. De ser así, la empresa es la encargada de dicho montaje. Cortinajes
Elgueta se queda con una copia de la factura realizada pero sin ningún tipo de
información del cliente.

### 2.2 Independiente

Además de ser el taller de la tienda Chantilly, también se encargan de hacer trabajos
de manera independiente. A pesar de que el proceso es similar, hay situaciones que
cambian. Por ejemplo, se hace una visita al lugar de instalación de las cortinas con
el objetivo de ver de primera fuente, los requerimientos del usuario (medidas, tipo,
materiales, etc ). Existe la posibilidad de que el cliente entregue los materiales o se
le genere un costo extra para la comprar de estos; se confecciona y se instala.

### 3. Organización de la empresa

![](https://image.ibb.co/m1aiOU/organizacion.png)


Vemos que hay un administrador, el cual se encarga de las negociaciones, tanto con
clientes como con la empresa Chantilly, se encarga de la toma de requerimientos y es el
tipo jefe de los equipos.
El equipo de diseño toma medidas, analiza el tipo y material y se pone manos a la obra
con la confección en papel de la cortina, para que luego el equipo de desarrollo pase a las
máquinas y empiece a construir el pedido, se hace el vínculo con la empresa externa ya que
dependiendo del tipo de venta la empresa les facilita los materiales.
El equipo de instalación, también dependiendo del tipo de acuerdo, se encarga de ir al
domicilio e instalar la cortina finalizando con la transacción.

### 4. Requerimientos

Pudimos notar 4 grandes falencias en la empresa, las cuales analizaremos y daremos una
propuesta de solución. Las falencias son las siguientes:
●
 Falta de calendario de desarrollo: La empresa no cuenta con una buena
organización; si en tiempo y plan de trabajo se trata, no hay un tiempo claro de
término de trabajo ni nada que lleve los registros, solo las facturas en caso de
Chantilly y los acuerdo de palabra en caso de ser independiente
●
 Falta de inventario: No se tiene conocimiento de lo que hay y lo que no hay.
Tampoco existe lo que manda Chantilly. Surge el problema de no saber si los
materiales necesarios están o no están a disposición. Solo se tiene un registro de
detalle en las facturas que se envían desde la empresa externa.
●
 Falta de registros de clientes: Existe una agenda física que lleva los datos de las
personas a las que se le han confeccionado cortinas, pero es muy propensa a
errores o la pérdida de datos. Se requiere una base de datos con las
especificaciones de cada uno para así tener una mejor base en caso de cualquier
inconveniente, también es conveniente tener este registro ya que así podemos tener
una buena noción o idea de lo que se ha vendido últimamente.
●
 Falta de registro de finanzas: No hay un seguimiento a las utilidades de la empresa.
La persona a cargo no sabe cuanto aproximadamente se ha generado en los últimos
meses, ni tampoco cuáles han sido los principales gastos.

### 4.1 Calendario de desarrollo.

### 4.1.1 Situación actual:

Actualmente en la empresa no existe un calendario de entregas que los pueda guiar
en el trabajo, es decir, los tiempos no están bien organizados y comúnmente se
encuentran con el problema de estar muy encima en las entregas. Los tiempos de
entrega solamente se anotan en las facturas o en acuerdos de palabra con el cliente.
Hace falta alguna buena distribución del trabajo para evitar este tipo de
inconvenientes.

### 4.1.2 Requerimientos:

1. Se requiere que al ingresar un pedido, se indique la fecha de entrega del
trabajo; además, que se puedan distribuir de buena manera los plazos y que
el software avise mediante una notificación, que se acerca una fecha de
entrega.
2. El usuario podrá agregar o quitar pedidos, modificar el calendario y agregar
algún tipo de notas necesarias.
3. El cliente necesita priorizar también entre pedidos, destacando la importancia
de las entregas independientes por sobre las de Chantilly.

### 4.1.3 Propuesta:

Crear una aplicación tipo calendario que cumpla con los requisitos que nos dió el
usuario. Que tenga una interfaz simple y que sea capaz de enviar notificaciones en
tiempo real si es que se acerca alguna fecha de entrega. Tendrá también botones de
agregar, modificar o quitar alguna tarea y una función que prioriza algún pedido por
sobre otro. Definirá los tiempos necesarios entre el el diseño y confección de cada
cortina

### 4.2 Inventario:

### 4.2.1 Situación actual:

Actualmente no hay registro de lo que se tiene y lo que no. No se lleva un conteo de
materiales para la confección ni el diseño. Se da el problema de no saber lo que hay
y lo que no hay. En el caso de los trabajos con Chantilly se tiene detalle solo de lo
que la empresa proporciona en la factura, aunque en ese caso la empresa externa
proporciona solamente lo justo y necesario.

### 4.2.2 Requerimientos:

1. Se requiere ingresar algún material en específico y que se pueda ir
descontando en tiempo real manualmente.
2. También se requiere una conexión directa con el calendario de desarrollo,
para así planificar que materiales se van a ocupar y no quedar sin
herramientas necesarias a mitad de camino.
3. Notificaciones en caso de que un material se esté agotando o también en
caso de que no se haya ocupado por un prolongado intervalo de tiempo.
4. Creación de informes de materiales utilizados y de materiales próximos a
acabar.

### 4.2.3 Propuesta de solución:

Crearemos una base de datos que nos ayude con el inventario, que despliegue una
lista rápida y sencilla de los materiales disponibles. Además tendrá una opción de
notificaciones para avisar que un material se está agotando. Botones fáciles de
utilizar para agregar y modificar materiales.

### 4.3 Registro de clientes

### 4.3.1 Situación actual:

Actualmente no hay un registro eficiente de las persona que contratan el servicio de
este negocio. Se tiene una agenda con los principales datos de quien hace un
pedido (nombre, dirección, teléfono), la cual no está ordenada de manera clara, lo
que hace difícil la obtención de algún dato anterior en particular. Tampoco se lleva
un registro que nos dé el tipo de pedido que el cliente hizo, y si es un cliente ya
habitual para la empresa. En el caso de Chantilly, solamente llegan los datos
básicos del cliente mediante la factura, y en caso de instalación, la dirección.

### 4.3.2 Requerimientos:

1. Se necesita una agenda virtual, la cual ayude al almacenamiento más
simplificado de datos.
2. Se necesita también llevar un registro de los pedidos realizados, para tener
una tendencia al respecto en los últimos meses.
3. El cliente debe poder agregar a una persona y a ésta poder asignarle uno o
más pedidos. Además, poder modificar datos básicos del usuario como
también poder eliminar registros.
4. El cliente necesita una herramienta que le de un registro de los pedidos en sí,
de todos los clientes para tener una noción de las preferencias de estos.
5. Se necesita también una herramienta para poder añadir notas al respecto.

### 4.3.3 Propuesta de solución:

Implementaremos una app que facilite todo el proceso de identificación del cliente
para el usuario, pudiéndose conectar con una base de datos para realizar las
llamadas y nos ayude con la extracción de datos. Podrá también generar informes
por cliente de materiales utilizados y observaciones pertinentes. Además realizará
informes tipo gráficos o tablas de como han sido los últimos pedidos en general, para
tener así alguna línea de tendencia del mercado. Para finalizar, agregamos botones
que facilitan el ingreso o modificaciones de algún cliente. Se agregará una celda
donde se ingrese el monto asignado al pedido del cliente.

### 4.4 Registro de finanzas:

### 4.4.1 Situación actual:

Actualmente no hay un registro estable de las finanzas de la empresa. El
dinero llega y se administra en una cuenta bancaria, pero no se lleva un conteo
específico de estas. No hay noción si durante el mes obtuvieron ganancias o no, o
qué tal han ido las ventas en los últimos meses. En consecuencia, tampoco hay un
registro de los gastos hechos por la empresa.

### 4.4.2 Requerimientos:

1. El cliente necesita tener un registro de las ganancias y también poder
agregar gastos o utilidades.
2. Se necesita también informes de meses anteriores
3. El cliente requiere tener una visualización tanto detallada como general de
los gastos realizados.

### 4.4.3 Solución propuesta:

Trabajaremos directamente con la base de datos de los clientes rescatando desde
allí, las ganancias generadas y así poder llevar un conteo más general de las
ganancias. Tendremos también la opción de generar informes por mes o por un
intervalo definido de tiempo. Se crearán botones para implementar gráficos de la
situación del mercado en el último tiempo.
