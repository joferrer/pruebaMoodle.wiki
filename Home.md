# Servidor de lanzamiento de pruebas externas para Moodle mediante LTI
Este proyecto, desarrollado con Node.js, actúa como un servidor de lanzamiento (Launch Server) compatible con LTI (Learning Tools Interoperability), permitiendo la integración de actividades externas en Moodle dentro de la plataforma Virtual Pregrado UFPS.

Su función principal es ofrecer un servicio POST de lanzamiento (Launch Endpoint) que Moodle consume para iniciar sesiones de evaluación externa y recibir calificaciones de actividades desarrolladas fuera del entorno de Moodle o en herramientas como H5P.

Además, el servidor incorpora un módulo de evaluación automática de código, que utiliza modelos de lenguaje (actualmente Gemini de Google) para analizar y calificar las respuestas enviadas por los estudiantes.

