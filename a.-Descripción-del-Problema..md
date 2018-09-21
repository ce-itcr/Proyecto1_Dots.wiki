<p align="center">
<a href = ""><img src="https://github.com/DotsCE1103/Proyecto1_Dots/blob/master/src/img/LOGOcolored.png" width="125"/></a>
</p>

## 1. Breve Descripción del Problema.

Dots es un proyecto referente al Curso de _Algoritmos y Estructuras de Datos I del ITCR_ por parte de la Carrera de _Ingeniería en Computadores_. 
Dots es un juego **multijugador** el cual consiste en una malla de puntos donde el jugador puede unir dichos puntos 
mediante un segmento de línea por turno. El objetivo del juego es **formar figuras geométricas para obtener puntos**. 
El jugador que complete una o más figuras geométricas con el segmento de su turno, obtendrá los puntos según la figura formada y la cantidad de figuras.

Las figuras geométricas tienen diferentes puntajes según la cantidad de segmentos que las compongan y su
forma. **Cada segmento vale dos puntos**. Cuando una figura se cierra, el área dentro de esta cambia de color y
no puede utilizarse más _(es decir ningún jugador puede unir puntos en el área interna)_.
Para Dots, Hay un servidor central que consiste en una aplicación en Java que escucha las
conexiones entrantes por un **Socket**. Cada aplicación cliente se ejecuta en una computadora y se conecta por
socket al servidor. Cuando el juego va a iniciar, **el servidor recibe la petición del cliente y lo ingresa en una cola**. En el momento que hayan dos o más jugadores, empieza el juego. Únicamente juegan dos jugadores a la
vez.


El servidor lleva el control completo del juego. Los clientes únicamente grafican lo que el servidor les envían.
Los clientes a su vez envían las acciones que realicen al servidor, el cual se encarga de mantener el estado del
juego completo. Toda la **comunicación** entre cliente y servidor es en formato **JSON**.

<p align="center">
<a href = ""><img src="https://res.cloudinary.com/dek4evg4t/image/upload/v1537488371/Dots/Untitled_Diagram.png" /></a>
</p>