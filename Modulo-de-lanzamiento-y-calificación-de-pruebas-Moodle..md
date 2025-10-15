# Modulo de lanzamiento y calificación de pruebas Moodle

El proyecto nace principalmente para ser el servicio que lanza y que a su vez sirve como puente entre Moodle y las herramientas de evaluación externa, permitiendo que los estudiantes puedan ver su calificación obtenida dentro de estas herramientas en su curso de Moodle en el Virtual Pregrado UFPS.

El proceso de lanzamiento de una prueba externa es el que se representa en el diagrama a continuación: 

<img width="670" height="372" alt="Diagrama de lanzamiento de una actividad desde Moodle" src="https://github.com/user-attachments/assets/913b4bcf-bd4e-4958-932d-7c5d63fb4c8c" />

## Proceso de lanzamiento

El proceso de lanzamiento, tal y como se indica en él diagrama, inicia en Moodle (Virtual Pregrado UFPS) desde donde se crea una actividad externa y se configura para que al lanzarse mande una petición POST:

```http
POST http://localhost:3000/api/launch/{id_de_la_prueba}HTTP/1.1
content-type: application/json
{
    "LTIData":"El payload o body de la petición la configura internamente el Moodle (VP_UFPS)"
}
```
>[!WARNING]
>Tal y como indica el ejemplo de la petición, la configuración del body de esta la configura internamente Moodle, por esto es importante saber que este software a sido probado con la versión 1.0/1.1 de LTI, no se asegura compatibilidad con la 1.3 o superiores, sobre todo, si estas verciones cambian la estructura del body o su funcionamiento. 

Como puede ver la petición en su url debe llevar una id que servirá para identificar la prueba que se lanzará. Para ello debe previamente haber configurado el servicio para incluir una nueva prueba.

2. Una vez llega la petición POST esta es procesada por Express y dirigida a la ruta donde se presta el servicio.
3. La petición debe incluir la 
