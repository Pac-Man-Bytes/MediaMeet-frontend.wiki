# Atributos No Funcionales

## Escenarios

### USABILIDAD

1. Primer Escenario:

 + **Fuente de estimulo**: El usuario final.
 + **Estimulo**: Inicio de sesión y creación de sala
 + **Ambiente**: Bajo condiciones normales de ejecución.
 + **Artefacto**: Login y Creación de sala.
 + **Respuesta**: Iniciar sesión y crear sala.
 + **Medida de respuesta**: Los usuarios nuevos deberían tardar entre 1 y 2 minutos los registrados 45 segundos máximo.

Demostración escenario:

![](https://cdn.discordapp.com/attachments/748398289514397717/786038531457941504/2020-12-08_20.15.02.gif)

2. Segundo Escenario:

 + **Fuente de estimulo**: El usuario final
 + **Estimulo**: Agregar una canción a la lista de reproducción.
 + **Ambiente**: Bajo condiciones normales de ejecución.
 + **Artefacto**: Componente de Sala.
 + **Respuesta**: El comportamiento realizado de manera exitosa.
 + **Medida de respuesta**: El usuario es capaz de agregar el recurso con solo hacer 1 click y escribir lo deseado.

![](https://media.discordapp.net/attachments/748248118214262955/786106202063896596/escenario2.gif?width=1338&height=703)


### DISPONIBILIDAD

1. Primer Escenario:

 + **Fuente de estimulo**: Usuarios dentro de una sala sin conexión a servicios externos.
 + **Estimulo**: Búsqueda de multimedia.
 + **Ambiente**: Bajo operaciones de indisponibilidad de proveedores.
 + **Artefacto**: Room, Api, Múltimedia.
 + **Respuesta**: Es posible responder a algunas peticiones del usuario las cuáles se encuentren en cache.
 + **Medida de respuesta**: El porcentaje de respuesta de peticiones es mayor que 0%

[Demo escenario](https://www.youtube.com/watch?v=7e9i3r6w32w)

2. Segundo Escenario:

 + **Fuente de estimulo**: Usuarios dentro de una sala.
 + **Estimulo**: Búsqueda de multimedia.
 + **Ambiente**: Bajo operaciones de alta demanda por parte de usuarios.
 + **Artefacto**: MediaMeet Api.
 + **Respuesta**: Es posible responder a la mayoría de peticiones realizadas por el usuario.
 + **Medida de respuesta**: El porcentaje de respuesta de peticiones es mayor que 90%

[Demo escenario](https://www.youtube.com/watch?v=3nJBDdUbRzQ)

### RENDIMIENTO

1. Primer Escenario:

 + **Fuente de estimulo**: Usuarios dentro de una sala.
 + **Estimulo**: Interacción con el contenido multimedia.
 + **Ambiente**: Bajo operaciones normales.
 + **Artefacto**: Reproductor y API.
 + **Respuesta**: Las interacciones realizadas sobre el contenido multimedia esta en sincronía con los demas usuarios en la sala.
 + **Medida de respuesta**: Desface menor a 3 segundos.


 ![](https://media.giphy.com/media/qNYYn8PX7SJYoTg9QQ/giphy.gif)




2. Segundo Escenario:

 + **Fuente de estimulo**: Usuarios dentro de una sala.
 + **Estimulo**: Consulta de multimedia a la API.
 + **Medio Ambiente**: Bajo operaciones normales.
 + **Artefacto**: MediaMeet API y Youtube API Externa.
 + **Respuesta**: Se atiende la petición consultando la API Externa.
 + **Medida de respuesta**: Latencia promedio de 0.5 segundo.

![](https://github.com/D4v0r/Datasets/blob/master/escenario6.gif)



### Escalabilidad

1. Primer Escenario:

 + **Fuente de estimulo**: Usuarios en múltiples salas
 + **Estimulo**: Creación de múltiples salas en la aplicación
 + **Ambiente**: Bajo operaciones de alta demanda.
 + **Artefacto**: Componente de Preroom y Room
 + **Respuesta**: Procesar los estímulos y cambiar los componentes de la infraestructura.
 + **Medida de respuesta**: La cantidad de usuarios concurrentes solicitando videos es mayor a 10.000

[<img src="https://cdn.discordapp.com/attachments/748398289514397717/786437251911254046/Screen_Shot_2020-12-09_at_10.40.49_PM.png" width="500"/>](https://cdn.discordapp.com/attachments/748398289514397717/786437251911254046/Screen_Shot_2020-12-09_at_10.40.49_PM.png)


![](https://cdn.discordapp.com/attachments/748398289514397717/786437051104362516/Screen_Shot_2020-12-09_at_10.37.47_PM.png)

![](https://cdn.discordapp.com/attachments/748398289514397717/786437118191730728/Screen_Shot_2020-12-09_at_10.37.18_PM.png)

![](https://cdn.discordapp.com/attachments/748398289514397717/786437013163212800/total_requests_per_second_1607565079.png)

![](https://cdn.discordapp.com/attachments/748398289514397717/786437028538613770/number_of_users_1607565079.png)

2. Segundo Escenario:

 + **Fuente de estimulo**: Usuarios en múltiples salas
 + **Estimulo**: Creación de múltiples salas en la aplicación
 + **Ambiente**: Bajo operaciones de alta demanda.
 + **Artefacto**: Instancia EC2 donde esta alojado el backend de la aplicación. 
 + **Respuesta**: Utilización eficiente de la capacidad de procesamiento
 + **Medida de respuesta**: Mantener el uso de CPU por debajo del 70%. 

![](https://cdn.discordapp.com/attachments/748398289514397717/786434353886134302/Screen_Shot_2020-12-09_at_10.28.24_PM.png)

[<img src="https://cdn.discordapp.com/attachments/748398289514397717/786438423229235210/Screen_Shot_2020-12-09_at_10.45.24_PM.png" width="500"/>](https://cdn.discordapp.com/attachments/748398289514397717/786438423229235210/Screen_Shot_2020-12-09_at_10.45.24_PM.png)
