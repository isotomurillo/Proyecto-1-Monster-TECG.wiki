Proyecto I – Monster TECG!

*Resumen:
Para este proyecto se pretende realizar un videojuego de cartas en java, el juego va a tener modalidad 1v1
donde cada jugador va a tener un deck de cartas que puede invocar para pelear contra el deck del
contrincante, el jugador que gana es el que baja en su totalidad la vida del oponente.
Existirán 3 tipos de cartas:
  -Esbirros: cartas que realizarán ataques y tendrán un costo en maná
  -Hechizos: llevaran a cabo una acción determinada
  -Eventos: se activarán mediante un evento condicionado
Deberá existir un sistema de maná para la invocación de cartas y un sistema de vida para cada jugador, perderá el jugador en llegar a 0
La aplicación se comunicará por sockets. Cada evento realizado por uno u otro de los jugadores implica que se debe enviar un mensaje a la otra aplicación para indicar el evento que se realizó. Se debe diseñar el protocolo de comunicación mediante JSON y utilizando Jackson para serializar y deserializar los mensajes.
El jugador debe poder elegir en ser anfitrión de la partida o unirse como invitado a una iniciada.

*A continuación se brinda el diagrama de clases utilizado para la implementación del código
![](https://github.com/isotomurillo/Proyecto-1-Monster-TECG/blob/main/Proyecto%201%20(1).png)

*Descripción Detallada:
 Como se puede ver en el diagrama existe una clase "Main" que es la principal, ésta llama a la clase del Menú. A partir de "Menú" el jugador selecciona si desea iniciar como anfitrión (clase Host) o como invitado (clase Player), a partir de estas tenemos la relación de las clases Mana, Health, Deck y Lista, para las opciones del juego. Luego vemos que la clase Carta está asociada directamente con el Deck y la Lista. Además la clase Json, OpenFile y Stack están relacionadas con el Deck. Por último la clase Nodo se relaciona con el Stack.


*Problemas encontrados:
 Se complicó la inclusión de de la forma para lograr el cambio de objetos entre los programas
 Además de la utilización de archivos Json

*Lecciones aprendidas:
Para este proyecto toco la investigación sobre el manejo de datos a través de Json y Jackson para la serialización y deserealización de los mensajes entre ambas aplicaciones.
Además la importancia de la utlización de una herramienta para distribución y planificación de los problemas a resolver para el desarrollo del proyecto, con mucha más razón cuando sea algo de gran magnitud, gracias a esto se aprendió a realizar una mejor división en cuanto a tareas de usuario y de las tareas asignadas a estas, así como la especificación de lo realizar en las mismas.




