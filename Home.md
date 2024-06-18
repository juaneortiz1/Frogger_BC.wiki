## Título: Frogger Battle Royale

### Autor
Juan Esteban Ortiz Pastra

### Resumen
Frogger Battle Royale es una adaptación del clásico juego Frogger con la particularidad de ser multijugador. Hasta 10 ranas pueden jugar simultáneamente, y el objetivo es cruzar la carretera y el río tantas veces como sea posible. El jugador que logre cruzar más veces gana la partida. Las ranas no pueden posicionarse en un lugar ocupado por otra rana.

### Descripción
#### Antecedentes
El juego original de Frogger fue desarrollado en 1981 por Konami. En el juego, los jugadores controlan una rana que debe cruzar una carretera y un río para llegar a su hogar. El desafío radica en evitar los obstáculos y coordinar los movimientos para llegar al destino.

#### Problema que se resuelve
Este proyecto busca modernizar el clásico juego de Frogger, introduciendo un modo multijugador que permite a varios jugadores competir entre sí en tiempo real. Este enfoque no solo revitaliza el interés en el juego, sino que también proporciona una plataforma para interactuar y competir de manera más dinámica.

#### Tecnologías utilizadas
- **Maven**: Para la gestión del proyecto y sus dependencias.
- **Java FX**: Para el desarrollo de la interfaz gráfica.
- **Patrón de diseño Factory Method**: Para la creación de objetos del juego.
- **Modelo-Vista-Controlador (MVC)**: Para organizar el código de manera modular y mantenible.

#### Diagramas
incluir diagramas UML que describan la estructura del proyecto


Claro, aquí tienes más historias de usuario que puedes incluir en tu wiki para cubrir más aspectos de tu proyecto:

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

#### Personalización de Ranas
**Descripción:**
Como Jugador
Quiero poder personalizar el aspecto de mi rana
Para diferenciarme de otros jugadores y hacer el juego más divertido.

**Criterios de Aceptación:**
- El sistema debe permitir a los jugadores seleccionar colores y patrones para sus ranas.
- La personalización debe ser visible para todos los jugadores en la partida.
- La interfaz debe proporcionar opciones de personalización antes de que comience la partida.

#### Guardar y Cargar Progreso
**Descripción:**
Como Jugador
Quiero poder guardar mi progreso y cargarlo más tarde
Para continuar jugando desde donde lo dejé.

**Criterios de Aceptación:**
- El sistema debe permitir a los jugadores guardar su progreso en cualquier momento.
- El progreso guardado debe incluir la puntuación y la posición actual de la rana.
- Los jugadores deben poder cargar su progreso desde el menú principal.


### Criterios de evaluación
- **Originalidad**: El juego introduce un modo multijugador innovador para un clásico.
- **Completitud**: La documentación y las historias de usuario permiten una clara comprensión del proyecto.
- **Claridad y ortografía**: La redacción es clara y sin errores ortográficos.
- **Calidad de las historias de usuario**: Las historias cumplen con los principios INVEST.
- **Desempeño en la presentación final**: Habilidades blandas demostradas durante la presentación.


