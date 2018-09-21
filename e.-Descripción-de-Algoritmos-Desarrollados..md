# Algoritmos.

Para el presente proyecto, se utilizaron los siguientes algoritmos:


1. Comunicación Cliente-Servidor
2. Reconocimiento de Figuras
3. Creación de Listas Enlazadas


## 1. Comunicación Cliente-Servidor.
<p align="center">
<a href = ""><img src="https://res.cloudinary.com/dek4evg4t/image/upload/v1537557352/Cliente-servidor.png" width="350"/>
</p>

**Descripción:** 
Algoritmo diseñado para manejar la comunicación entre el los clientes y el servidor; desde el manejo de turnos y puntaje hasta la sincronización de la pantalla de los jugadores para que se esté jugando al mismo tiempo.

**Implementación:**
Se implementa utilizando Sockets TCP, los cuales se abren y se cierran dependiendo de si hay o no algo que enviar o recibir (por parte del servidor o cualquier cliente). Al crear las clases POJO (Plain Old Java Object) de cliente y servidor, las cuales tienen por atributos los datos del juego (turno, puntajes, matriz de malla, lista de líneas), se puede crear un ObjectMapper (clase de la biblioteca jackson para crear json), el cual se utilizará para enviar y recibir todos estos datos, así permitiendo al servidor controlar el juego y sincronizar la pantalla de ambos clientes. Además, este algoritmo detecta si hay al menos dos jugadores esperando jugar, de lo contrario el jugador se pone en una cola de espera hasta conseguir un oponente; por otro lado, si hay una partida en curso, todos los jugadores que intenten entrar serán puestos en una cola (queue), en la cual esperarán su turno para jugar.


```java
	public void run() {
		try {
		serverSocket = new ServerSocket(port1);
		clientSocket = serverSocket.accept();
		out = new PrintWriter(clientSocket.getOutputStream());
		in = new BufferedReader(new InputStreamReader(clientSocket.getInputStream()));
		String inputLine;
		while (true) {
			inputLine = in.readLine();
			System.out.println(inputLine);
		        out.println(Server_com.sendToClient());
			
		}
		}catch (Exception e) {
			System.out.println(e);
		}
```

## 2. Reconocimiento de Figuras.
<p align="center">
<a href = ""><img src="https://res.cloudinary.com/dek4evg4t/image/upload/v1537557352/422070076ddb3b0733e097ac7c80b45f.jpg" width="400"/>
</p>


**Descripción:**
Algoritmo diseñado para reconocer diversas figuras creadas a través de cuadrados y triángulos en la malla de juego para así sumar puntos al jugador que las consiga crear.

**Implementación:**
Al crearse la malla del juego (matriz), se crea simultaneamente una lista vacía, en la cual se van introduciendo las líneas creadas uniendo los puntos. Luego de esto, al enviar la línea y malla al servidor, este las analiza y crea un diccionario (HashMap) para guardar los dos puntos que se unieron a partir de las líneas. El servidor luego procede a analizar la lista de líneas, leyendo el recorrido desde la última línea creada a todo lo que se conecte con esta, si se logra llegar al mismo punto de origen desde otro punto, entonces esto significará que se cerró la figura que se estaba creando. Luego de esto, lo único que sigue es agregar los puntos al jugador al cual le pertenece el punto en el cual se completó la figura, cambiar el turno e imprimir la pantalla en la interfaz gráfica de ambos clientes simultaneamente.


```java
```


## 3. Creación de Listas Enlazadas.
**Descripción:** 
Algoritmo diseñado para crear listas enlazadas de nodos para ser enviadas al servidor y a los clientes durante el transcurso del juego.

**Implementación:**
Para implementar la las listas enlazadas se creo una clase "NodeList" que tenga el valor del siguiente nodo, el nombre del punto y un valor para otra lista. Esta clase contiene dos constructor, setters y getters y por ultimo un "display" de los datos. Después de esto se crea otra clase llamada "List" que va tener el valor del último nodo que se agregó, también va tener dos constructores, uno que cree un nodo con el valor de List y otro que cree un nodo con el valor del nombre del circulo y por último va tener una función que llame a la función "display". Se utiliza en la creación del diccionario y en el nombramiento de los botones.


```java
package app.server;

public class NodeList {

	public String pointNumber;
	public List matrix;
	
	public NodeList next;
	
	public NodeList(String pointNumber) {
		
		this.pointNumber = pointNumber;	
		
	}
	
	public NodeList(List matriz) {
		this.matrix = matriz;
		
	}
	
	public String getPointNumber() {
		
		return pointNumber;
		
	}
	
	public List getNodeNumber() {
		return matrix;
	}
	
	public void display() {
		
		System.out.println(pointNumber + ".");
		System.out.println(matrix + ".");
		
	}
	
	
}
```


<p align="center">
<a href = ""><img src="https://github.com/DotsCE1103/Proyecto1_Dots/blob/master/src/img/LOGOcolored.png" width="200"/>
</p>
