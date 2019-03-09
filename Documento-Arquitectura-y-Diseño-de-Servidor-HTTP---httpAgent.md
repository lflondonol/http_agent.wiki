<div align="center">
<H1> Arquitectura, Diseño y Construcción Servidor http <br>
HTTP AGENT </H1>
UNIVERSIDAD EAFIT - 2019<br> 
John Faber Florez Vasco <br>
Luisa Fernanda Restrepo Gutierrez <br>
Luis Fernando Londoño Londoño <br> 
---------------------------------------------------------------------------------------------------------------
</div>
<div align="justify">
<H2> 1. INTRODUCCIÓN </H2>
El objetivo de esta práctica consiste en la implementación de un servidor http desarrollado desde cero, este no consiste en desarrollar un framework web, sino diseñar e implementar exclusivamente la atención de peticiones http.

En este documento estamos realizando una especificación detallada de la implementación, realizando una lista específica de requisitos a cumplir, mostrando la arquitectura en diferentes vistas, así como el diseño representado en diagrama de clases y de secuencia. Finalmente mostramos un diagrama de como desplegamos el servidor, para finalizar con unas conclusiones y aprendizajes de esta práctica.

<H2> 2. REQUISITOS </H2>

1. Recibir peticiones: el servidor recibirá las peticiones enviadas por el web browser y las redireccionará al componente responsable.

2. Validar peticiones: el servidor tendrá la capacidad de validar las peticiones a través de un conjunto de archivos que funcionarán como certificadores.

3. Procesar peticiones: el servidor sacará la información necesaria del request y buscará el recurso requerido de las peticiones válidas.

4. Almacenar trazabilidad: el servidor almacenará la trazabilidad de las peticiones.

5. Responder peticiones: el servidor responderá a las peticiones según el resultado de la validación y procesamiento de este.

<H2> 3. RESTRICCIONES </H2>

Del planteamiento del problema, se han definido varias restricciones y condiciones que son adoptadas en la implementación del servidor http, estas restricciones se consolidan en:

1. Un servidor http no es un framework web y en ningún momento este ejercicio consiste en desarrollar
un framework web de prueba. 

2. Implementará exclusivamente la atención de peticiones http. La labor de, por ejemplo, enrutar una petición de acuerdo al verbo HTTP y al path, o, serializar un deserializar un payload (e.g. un JSON) no hace parte del diseño e implementación que tiene a cargo.

<H2> 4. VISTA DE ARQUITECTURA </H2>
<H3> 4.1. Bases del Diseño Arquitectónico </H3>
Como iniciativa del equipo y queriendo producir valor añadido al desarrollo, partimos de varios conceptos para el desarrollo de este servidor, empleamos los conceptos y nos pusimos como reto lograr su implementación:

1. Una estructura basada en el concepto de arquitectura para agentes  BDI (Belife, Desired, Intentions), cada uno de estos elementos agrupa de forma específica estructuras y comportamientos propios, buscamos con esto la separación de responsabilidades y seguir el principio de bajo acoplamiento y alta cohesión. 

2. Validaciones de la confiabilidad de la URL, como una manera que el servidor no solo tuviera capacidad de responder a las operaciones propias de un servidor http, si no que además se pudiera dar un manejo de asegurar peticiones confiables a partir del conceptos de minería de datos para garantizar su fidelidad. Se podrían configurar directivas que permita las validaciones.

3. Manejo de colas en la atención de las peticiones con el fin de buscar una mejor respuesta a las peticiones http, se planteo el diseño de un servidor de colas básico para lo cual se debieron hacer pruebas de concepto que permitieran una integración adecuada. Se descataron todas aquellas soluciones o propuesta que requirieran un recurso adicional con un servidor de aplicaciones, caso JMS, también se consideró la opción de usar MQTT, igualmente se descartó ya que requería un broker como recurso. Dos opciones de implementación:

* BlockingQueue: La interfaz Java BlockingQueue en el paquete java.util.concurrent representa una cola en la que se permite el manejo subprocesos y tomar instancias. Se conoce como un manejo de colas bloqueantes. Normalmente se utiliza un BlockingQueue para tener en el subproceso producir objetos, que otro subproceso consume. Vista de colas con BlockingQueue:

![blocking-queue](https://user-images.githubusercontent.com/5085987/53848974-553ffa80-3f84-11e9-91b4-e15b10261404.png)

* Java NIO: Non-blocking Server: Una tubería de IO sin bloqueo es una cadena de componentes que procesa IO sin bloqueo. Esto incluye tanto la lectura como la escritura de IO de forma no bloqueante.Un canal de IO no bloqueante puede usar un solo hilo para leer mensajes de múltiples transmisiones. Esto requiere que los flujos puedan cambiarse al modo de no bloqueo. Cuando está en modo no bloqueante, una secuencia puede devolver 0 o más bytes cuando intenta leer datos de ella. Los 0 bytes se devuelven si el flujo no tiene datos para leer. Los bytes de 1+ se devuelven cuando el flujo realmente tiene algunos datos para leer. El siguiente gráfico ilustra como es el funcionamiento:

![non-blocking-server-4](https://user-images.githubusercontent.com/5085987/53849022-79034080-3f84-11e9-900d-860da2e5f5a3.png)

Para los dos conceptos de colas, se realizaron pruebas de concepto e implementaciones (se deja el código como evidencia), para la integración al desarrollo final no se lograron incluir por dos razones:
* La cola bloqueanta por sus características no  permitía que el funcionamiento del servidor http como principal reto, realizara las operaciones de forma adecuada.

* El servidor NIO se implementó, un error al recibir el mensaje de los buffers no hizo posible su integración, en los diferentes forros se plantean soluciones que no dieron solución al problema.

<H3> 4.2. Base tecnológica </H3>

Para el desarrollo de este servidor se utilizo java nativo, no se usaron componentes que hicieran parte de ningún framework o liberías con componentes construidos por terceros.

<H3> 4.3. Modelo final de la arquitectura </H3>

De la arquitectura inicial, no se realizaron modificaciones, finalmente se implementó lo propuesto.

![http agent architecture](https://user-images.githubusercontent.com/5085987/53848896-0d20d800-3f84-11e9-9ec2-4491086f606e.png)

<H2> 5. VISTA DE DISEÑO </H2>
<H3> 5.1. Decisiones de Diseño </H3>
* Buscamos cumplir con los principios de una arquitectura con bajo acoplamiento y alta cohesión, para lo cual cada componente de la solución tiene sus propias responsabilidades.

* La composición por encima de la herencia, solo se realizan extensiones de elementos de librerías.

* No usar servicios externos para el manejo de las colas, esto a partir de pruebas de concepto realizadas.

<H3> 5.2. Diagrama de Clases </H3>

<img src="https://s3.us-east-2.amazonaws.com/eafitrequisitos/classModelHttpAgentl.png" />

<H3> 5.3. Diagrama de Secuencia </H3>

![http agent architecture-dsecuencia1](https://user-images.githubusercontent.com/5085987/53848922-245fc580-3f84-11e9-92bd-08b344715ce8.png)

![http agent architecture-dsecuencia2](https://user-images.githubusercontent.com/5085987/53848939-35103b80-3f84-11e9-9dcd-6afe8a0a33c5.png)

<H2> 6. VISTA DE DESPLIEGUE </H2>

![despliegue](https://user-images.githubusercontent.com/5085987/53850902-cda9ba00-3f8a-11e9-909f-ba15ba0df5fe.png)

<H2> 7. CONCLUSIONES Y APRENDIZAJE </H2>

El desarrollo de este tipo de soluciones, requiere profundizar en conocimientos que van más halla del uso de la tecnología, implica tener muy buenas bases conceptuales y ante todo máxima capacidad para el diseño desde una perspectiva de ingeniería muy superior.

Realizar pruebas de concepto son claves, aunque una prueba de concepto requiere tiempo, es necesario que se realicen para garantizar decisiones de diseño adecuadas y reconocer antes del desarrollo las restricciones, incluso de conocimientos o bases sólidas conceptuales.

Si bien el reto para este trabajo era de construir un manejador de colas a partir de NIO, la robuztés de esta propuesta en Java es de importante complejidad, se logró realizar el servidor pero al momento de integrarlo los resultados no permitieron hacer parte de la solución.

Otra de las experiencias fue realizar un servidor con BlockingQueue, sus restricciones y características de una cola bloqueante no permitían un manejo adecuado de las peticiones.

Para esta versión, se optó por manejar una cola simple con el fin de mantener el concepto de la propuesta inicial.  

<H2> 8. REFERENCIAS BIBLIOGRÁFICAS </H2>
[1]. http://tutorials.jenkov.com/java-nio/non-blocking-server.html <br>
[2]. http://tutorials.jenkov.com/java-util-concurrent/blockingqueue.html <br>
[3]. https://tools.ietf.org/html/rfc2616#section-9.4 

</div>


