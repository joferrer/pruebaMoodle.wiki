# Servidor de lanzamiento de pruebas externas para Moodle mediante LTI

Este proyecto, desarrollado con Node.js, actúa como un servidor de lanzamiento (Launch Server) compatible con LTI (Learning Tools Interoperability), permitiendo la integración de actividades externas en Moodle dentro de la plataforma Virtual Pregrado UFPS.

Su función principal es ofrecer un servicio POST de lanzamiento (Launch Endpoint) que Moodle consume para iniciar sesiones de evaluación externa y recibir calificaciones de actividades desarrolladas fuera del entorno de Moodle o en herramientas como H5P.

Además, el servidor incorpora un módulo de evaluación automática de código, que utiliza modelos de lenguaje (actualmente Gemini de Google) para analizar y calificar las respuestas enviadas por los estudiantes.

## Arquitectura 

<img width="738" height="383" alt="arquitectura general del software" src="https://github.com/user-attachments/assets/872f6720-7333-4c23-b065-c7f2dcab449d" />

El proyecto incluye dos servicios principales: el lanzamiento y calificación de herramientas externas a moodle con LTI 1.0/1.1 y la evaluación de código Arduino usando modelos de lenguaje. 


