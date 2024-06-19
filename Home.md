## Frogger Battle Royale

### Autor
Juan Esteban Ortiz Pastrana

![_09b739ae-ca38-4e99-8ec7-befc09ef1daa](https://github.com/juaneortiz1/Frogger_BC/assets/97971732/e5573db3-dfa3-4c92-b551-447b6e143f9f)


### Resumen
Frogger Battle Royale es una adaptación del clásico juego Frogger con la particularidad de ser multijugador. Hasta 10 ranas pueden jugar simultáneamente, y el objetivo es cruzar la carretera y el río tantas veces como sea posible. El jugador que logre cruzar más veces gana la partida. Las ranas no pueden posicionarse en un lugar ocupado por otra rana.

### Descripción
#### Antecedentes
![image](https://github.com/juaneortiz1/Frogger_BC/assets/97971732/701ec9e0-2e3c-4553-99cc-eee460dae1c1)

El juego original de Frogger fue desarrollado en 1981 por Konami. En el juego, los jugadores controlan una rana que debe cruzar una carretera y un río para llegar a su hogar. El desafío radica en evitar los obstáculos y coordinar los movimientos para llegar al destino.


#### Problema que se resuelve

Este proyecto busca modernizar el clásico juego de Frogger, introduciendo un modo multijugador que permite a varios jugadores competir entre sí en tiempo real. Este enfoque no solo revitaliza el interés en el juego, sino que también proporciona una plataforma para interactuar y competir de manera más dinámica.

![_c16ba5a3-cb46-4003-8162-fb25df567116](https://github.com/juaneortiz1/Frogger_BC/assets/97971732/6b34c70a-9cd9-482d-b52b-78e1a51d92b8)


#### Tecnologías utilizadas
- **Maven**: Para la gestión del proyecto y sus dependencias.
- **Java**: Manejo de la logica del proyecto
- **Azure**: Despliegue de la aplicacion
- **Java FX**: Para el desarrollo de la interfaz gráfica.
- **Patrón de diseño Factory Method**: Para la creación de objetos del juego.
- **Modelo-Vista-Controlador (MVC)**: Para organizar el código de manera modular y mantenible.

#### Diagramas

![image](https://github.com/juaneortiz1/Frogger_BC/assets/97971732/5cb4c700-fc16-4ec9-b691-7df64f39fdee)
![image](https://github.com/juaneortiz1/Frogger_BC/assets/97971732/cfee0df0-07e6-48b4-9ab0-8556020cce18)
![image](https://github.com/juaneortiz1/Frogger_BC/assets/97971732/22b3c06f-b83c-468b-b9a5-8fb390c8c252)


### Historias de Usuario

#### Consultar la Puntuación
**Descripción:**
Como Jugador
Quiero poder consultar mi puntuación actual
Para saber mi progreso y compararme con otros jugadores.

**Criterios de Aceptación:**
- El sistema debe permitir al jugador ver su puntuación actual en cualquier momento durante el juego.
- La puntuación debe actualizarse en tiempo real a medida que el jugador cruza la carretera y el río.
- La interfaz debe mostrar un tablero de puntuaciones con las puntuaciones de todos los jugadores.

#### Conectarse a una Partida en Curso
**Descripción:**
Como Jugador
Quiero poder conectarme a una partida ya iniciada
Para unirme a mis amigos y jugar con ellos.

**Criterios de Aceptación:**
- El sistema debe permitir a los jugadores unirse a partidas en curso hasta un máximo de 10 jugadores.
- Los nuevos jugadores deben empezar con una puntuación de cero.
- La interfaz debe indicar claramente que el jugador se ha unido a una partida en curso.

#### Ser Host de una Partida
**Descripción:**
Como Jugador
Quiero poder ser el host de una partida
Para invitar a otros jugadores y controlar la configuración del juego.

**Criterios de Aceptación:**
- El sistema debe permitir a un jugador crear una nueva partida y convertirse en el host.
- El host debe poder invitar a otros jugadores a unirse a la partida.
- La interfaz debe indicar claramente quién es el host de la partida.

#### Configurar Parámetros del Juego (Dificultad)
**Descripción:**
Como Host
Quiero poder modificar los parámetros del juego (modo fácil, medio, difícil)
Para ajustar la dificultad y mejorar la experiencia de juego.

**Criterios de Aceptación:**
- El sistema debe permitir al host seleccionar el nivel de dificultad antes de que comience la partida.
- Los modos de dificultad deben ajustar la velocidad de los obstáculos y otros parámetros del juego.
- La interfaz debe reflejar claramente la dificultad seleccionada.

#### Iniciar y Terminar la Partida
**Descripción:**
Como Host
Quiero poder iniciar y terminar la partida
Para controlar el tiempo de juego y declarar un ganador.

**Criterios de Aceptación:**
- El host debe tener un botón para iniciar la partida una vez que todos los jugadores estén listos.
- El host debe poder terminar la partida en cualquier momento.
- Al finalizar la partida, el sistema debe mostrar un resumen con las puntuaciones finales y declarar al ganador.




### Criterios de evaluación
- **Originalidad**: El juego introduce un modo multijugador innovador para un clásico.
- **Completitud**: La documentación y las historias de usuario permiten una clara comprensión del proyecto.
- **Claridad y ortografía**: La redacción es clara y sin errores ortográficos.
- **Calidad de las historias de usuario**: Las historias cumplen con los principios INVEST.
- **Desempeño en la presentación final**: Habilidades blandas demostradas durante la presentación.


