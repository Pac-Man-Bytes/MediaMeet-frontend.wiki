# Atributos No Funcionales

## Escenarios

### USABILIDAD

1. Primer Escenario:

 + **Fuente de estimulo**: El usuario final.
 + **Estimulo**: Inicio de sesión y creación de sala
 + **Medio Ambiente**: Bajo condiciones normales de ejecución.
 + **Artefacto**: Login y Creación de sala.
 + **Respuesta**: Iniciar sesión y crear sala.
 + **Medida de respuesta**: Los usuarios nuevos deberían tardar entre 1 y 2 minutos los registrados 45 segundos máximo.


2. Segundo Escenario:

 + **Fuente de estimulo**: El usuario final
 + **Estimulo**: Agregar una canción a la lista de reproducción.
 + **Medio Ambiente**: Bajo condiciones normales de ejecución.
 + **Artefacto**: Componente de Sala.
 + **Respuesta**: El comportamiento realizado sin efectos secundarios.
 + **Medida de respuesta**: El recurso se agrega a la lista de reproducción si ya se está reproduciendo algo, si no se reproduce.

### DISPONIBILIDAD

 + **Fuente de estimulo**: Usuarios dentro de una sala sin conexión a servicios externos.
 + **Estimulo**: Búsqueda de multimedia.
 + **Medio Ambiente**: Bajo operaciones de indisponibilidad de proveedores.
 + **Artefacto**: Room, Api, Múltimedia.
 + **Respuesta**: Es posible responder a algunas peticiones del usuario las cuáles se encuentren en cache.
 + **Medida de respuesta**: El porcentaje de respuesta de peticiones es mayor que 0%

### RENDIMIENTO

1. Primer Escenario:

 + **Fuente de estimulo**: Usuarios dentro de una sala.
 + **Estimulo**: Interacción con el contenido multimedia.
 + **Medio Ambiente**: Bajo operaciones normales.
 + **Artefacto**: Reproductor y API.
 + **Respuesta**: Las interacciones realizadas sobre el contenido multimedia esta en sincronía con los demas usuarios en la sala.
 + **Medida de respuesta**: Desface menor a 2 segundos.


2. Segundo Escenario:

 + **Fuente de estimulo**: Usuarios dentro de una sala.
 + **Estimulo**: Consulta de multimedia a la API.
 + **Medio Ambiente**: Bajo operaciones normales.
 + **Artefacto**: MediaMeet API y Youtube API Externa.
 + **Respuesta**: Se atiende la petición consultando la API Externa.
 + **Medida de respuesta**: Latencia promedio de 0.5 segundo.

### Escalabilidad

1. Primer Escenario:

 + **Fuente de estimulo**: Usuarios en múltiples salas
 + **Estimulo**: Creación de múltiples salas en la aplicación
 + **Medio Ambiente**: Bajo operaciones de alta demanda.
 + **Artefacto**: Componente de Preroom y Room
 + **Respuesta**: Procesar los estímulos y cambiar los componentes de la infraestructura.
 + **Medida de respuesta**: El consumo de memoria no supera el 80%