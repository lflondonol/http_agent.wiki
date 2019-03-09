<div align="center">
<H1> Arquitectura, Diseño y Construcción Servidor http <br>
HTTP AGENT </H1>
UNIVERSIDAD EAFIT - 2019<br> 
John Faber Florez Vasco <br>
Luisa Fernanda Restrepo Gutierrez <br>
Luis Fernando Londoño Londoño <br> 
-------------------------------------------------------------------------------------------------<br>
</div>

## GENERALIDADES
A partir de unos requisitos y retricciones que el problema plantea, se ha Diseñado y construido un servidor http basados es las especificación de http 1.1.

Tres aspectos importantes fueron tomados como insumos para las decisiones de diseño que se tomaron:
* Nos basamos en el concepto de arquitectura basada en agentes (BDI) y tener una separación de responsabilidades bien determinada.
* Validación de confianza de las peticiones a partir de búsquedas basada en concepto de minería de datos
* Manejo de un servidor de colas para atender después de ser certificada la confianza de la petición.

## Decisiones de diseño
* Buscamos cumplir con los principios de una arquitectura con bajo acoplamiento y baja cohesión, para lo cual cada componente de la solución tiene sus propias responsabilidades.

* La composición por encima de la herencia, solo se realizan extensiones de elementos de librerías.
* No usar servicios externos para el manejo de las colas, esto a partir de pruebas de concepto realizadas.
* Un diseño orientado a que se desarrolle código limpio

## Modelo de clases

<img src="https://s3.us-east-2.amazonaws.com/eafitrequisitos/classModelHttpAgentl.png" />

