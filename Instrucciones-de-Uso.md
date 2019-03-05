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
5. Si los anteriores fueron exitosos, usted debe visualizar el siguiente mensaje en consola:
> Servidor activo. Se escucha la conexión por el puerto 8097.

## 2. Solicitud Http Request
Las únicos métodos implementados fueron GET, POST, PUT y DELETE.
Para realizar una solicitud lo puede hacer mediante el browser en donde debe colocar como ruta inicial localhost:8097/ y el recurso que desee buscar, por ejemplo: localhost:8097/index.html. Recuerde que el servidor se compone de unos certificadores que contienen las rutas válidas, por esto, si ingresa una ruta que no se encuentre en uno de estos certificadores la solicitud será rechazada y no se procesará.

# SOPORTE
En caso de tener dudas nos pueden dejar un comentario.



