<div align="center">
<H1> Arquitectura, Diseño y Construcción Servidor http <br>
HTTP AGENT </H1>
<H2>INSTRUCCIONES DE USO </H2>

UNIVERSIDAD EAFIT - 2019<br> 
John Faber Florez Vasco <br>
Luisa Fernanda Restrepo Gutierrez <br>
Luis Fernando Londoño Londoño <br> 
</div>

# INTRODUCCIÓN
El objetivo de esta práctica consiste en la implementación de un servidor http desarrollado desde cero, este no consiste en en desarrolla un framework web, sino diseñar e implementar exclusivamente la atención de peticiones http.

# REQUISITOS TÉCNICOS
- Navegador web o herramienta para pruebas de integración como Postman o Curl.
- Java 1.8.0
- IDE como Netbeans o Eclipse

# EJECUCIÓN

## 1. Iniciar Servidor
1. Descargue el proyecto o clonelo usando la siguiente url https://github.com/lflondonol/http_agent/
2. Inicialize el IDE y abra el proyecto.
3. Verifique que no se generen errores en este.
4. Ejecute el proyecto.
5. Si los anteriores pasos fueron exitosos, usted debe visualizar el siguiente mensaje en consola:
> Servidor activo. Se escucha la conexión por el puerto 8099.

## 2. Solicitud Http Request
### 2.1 Usando el navegador
Para realizar una solicitud mediante el navegador utilice la ruta inicial localhost:8099/ y el recurso que desee buscar, por ejemplo: localhost:8099/index.html, como se puede ver en la siguiente imagen se obtiene una respuesta del servidor.

![screenshot_1](https://user-images.githubusercontent.com/5085987/53843539-c4abef00-3f70-11e9-981d-bc542c4f15a7.png)

Recuerde que el servidor se compone de unos certificadores que contienen las rutas válidas, por esto, si ingresa una ruta que no se encuentre en uno de estos certificadores, por ejemplo, localhost:8099/indexconbugs.html la solicitud será rechazada y no se procesará.

![screenshot_2](https://user-images.githubusercontent.com/5085987/53843691-53207080-3f71-11e9-8f76-078c17f2b0c7.png)

Los certificadores se encuentran dentro de la carpeta Certifiers dentro del paquete Repository. Allí puede editar, adicionar y eliminar certificadores y/o rutas.

### 2.2 Usando Postman
El objetivo con las pruebas con postman es verificar si todas las peticiones válidas devuelven un 200, las peticiones inválidas un 404 y las peticiones no implementadas un 501, para esto debe realizar los siguientes pasos: 
- Instale postman y descargue el proyecto de pruebas que se encuentra en el proyecto.
- Importe el archivo en postman.
- Ejecute las pruebas.

Como se puede ver en la siguiente imagen, se han corrido las pruebas en postman y la mayoría de estas son exitosas, a excepción del uso del verbo HEAD que no logra obtener respuesta, pero al probarlo en CURL si se obtiene.

Resultado Postman
![postman](https://user-images.githubusercontent.com/5085987/53852682-dbfad480-3f90-11e9-9c91-cb81d1a3b099.png)

Resultado Curl

![curl](https://user-images.githubusercontent.com/5085987/53853543-e5397080-3f93-11e9-8be2-598334863652.png)

# SOPORTE
En caso de tener dudas nos pueden dejar un comentario.



