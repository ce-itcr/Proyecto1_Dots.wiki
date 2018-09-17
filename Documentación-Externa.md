<p align="center">
<a href = ""><img src="https://github.com/DotsCE1103/Proyecto1_Dots/blob/master/src/img/LOGOcolored.png" width="200"/></a>
</p>

## 1. Breve Descripción del Problema.

Dots es un proyecto referente al Curso de _Algoritmos y Estructuras de Datos I del ITCR_ por parte de la Carrera de _Ingeniería en Computadores_. 
Dots es un juego multijugador el cual consiste en una malla de puntos donde el jugador puede unir dichos puntos 
mediante un segmento de línea por turno. El objetivo del juego es formar figuras geométricas para obtener puntos. 
El jugador que complete una o más figuras geométricas con el segmento de su turno, obtendrá los puntos según la figura formada y la cantidad de figuras.

## 2. Planificación y Administración del Proyecto.

### 2.1 Historias de Usuario.
```
2.1.1 Como usuario, deseo tener un juego que posea lógica en un servidor.
  Como usuario, deseo poder elegir la cantidad de columnas y filas que tenga mi malla por partida. 
  Como usuario, deseo obtener puntaje dependiendo de área cubierta al cerrar segmentos.
  Como usuario, deseo obtener puntaje dependiendo de la figura formada.
  Como usuario, deseo que se muestren las reglas del juego en una pantalla aparte.
  Como usuario, deseo que cada jugador tenga un turno para hacer su jugada
  Como usuario, deseo que solo interactúen dos jugadores por partida.
  Como usuario, deseo que no se puedan unir puntos dentro del área de las figuras que ya están formadas.

2.1.2 Como usuario, deseo usar la aplicación con una interfaz gráfica para el juego en la computadora.
  Como usuario, deseo que en mi aplicación se muestre la malla de puntos.
  Como usuario, deseo que en mi aplicación se muestren los segmentos que van uniendo ambos jugadores.
  Como usuario, deseo que se diferencien ambos jugadores por medio de colores.
  Como usuario, deseo que la aplicación muestre el puntaje y los turnos de cada jugador.


```

### 2.2 Distribución de Historias de Usuario por Criticidad.
```
2.2.1 Alta.
  Como usuario, deseo obtener puntaje dependiendo de la figura formada.
  Como usuario, deseo obtener puntaje dependiendo de área cubierta al cerrar segmentos.
  Como usuario, deseo que cada jugador tenga un turno para hacer su jugada
  Como usuario, deseo que solo interactúen dos jugadores por partida.
  Como usuario, deseo que en mi aplicación se muestre la malla de puntos.

2.2.2 Media.
  Como usuario, deseo que no se puedan unir puntos dentro del área de las figuras que ya están formadas.
  Como usuario, deseo que en mi aplicación se muestren los segmentos que van uniendo ambos jugadores.
  Como usuario, deseo que se diferencien ambos jugadores por medio de colores.
  Como usuario, deseo que la aplicación muestre el puntaje y los turnos de cada jugador.
    
2.2.3 Baja.
  Como usuario, deseo poder elegir la cantidad de columnas y filas que tenga mi malla por partida. 
  Como usuario, deseo que se muestren las reglas del juego en una pantalla aparte.


```

### 2.3 Distribución de Historias de Usuario por Frecuencia.
```
2.3.1 Muy a Menudo.
  Como usuario, deseo obtener puntaje dependiendo de área cubierta al cerrar segmentos.
  Como usuario, deseo obtener puntaje dependiendo de la figura formada.
  Como usuario, deseo que cada jugador tenga un turno para hacer su jugada
  Como usuario, deseo que solo interactúen dos jugadores por partida.
  Como usuario, deseo que en mi aplicación se muestre la malla de puntos.

2.3.2 A menudo.
  Como usuario, deseo poder elegir la cantidad de columnas y filas que tenga mi malla por partida.
  Como usuario, deseo que no se puedan unir puntos dentro del área de las figuras que ya están formadas.
  Como usuario, deseo que en mi aplicación se muestren los segmentos que van uniendo ambos jugadores.
  Como usuario, deseo que la aplicación muestre el puntaje y los turnos de cada jugador.
  Como usuario, deseo que se diferencien ambos jugadores por medio de colores.
    
2.3.3 Rara Vez.
  Como usuario, deseo que se muestren las reglas del juego en una pantalla aparte.

```

### 2.4 Plan de Iteración para un Desarrollo Incremental.

### 2.5 Descomposición de cada historia de Usuario en Tareas.

```
2.5.1 Funcionalidad del juego

 2.5.1.1 Creación de botones (puntos a unir)
   Línea de unión
   Unir solo puntos adyacentes

 2.5.1.2 Manejo de turnos (diferenciar con diferentes colores)

 2.5.1.3 Cambio de color 
   Líneas
   Puntos
   Figuras

 2.5.1.4 Reconocimiento de figuras
   Cuadrados
   Triángulos
   Combinaciones

 2.5.1.5 Puntaje

 2.5.1.6 Deshabilitar área de figuras creadas

 2.5.1.7 Finalización del juego

2.5.2 Comunicación servidor - cliente
  2.5.2.1 Servidor
    Configurar “push”.
    Reconocer cuándo ya hay una partida en curso.
    Poner jugador en cola de espera.
    Reconocimiento de turno.
    Reconocimiento de movimientos de ambos jugadores.
    Reconocer finalización y comenzar nuevo juego para jugadores en cola.

  2.5.2.2 Cliente
    Configurar “pull” cada cierto tiempo.
    Reconocer cuándo ya hay una partida en curso.
    Entender cuándo se está en la cola de espera y desplegar en interfaz.
    Reconocimiento de turno.
    Reconocimiento de movimientos de ambos jugadores (diferentes colores).
  2.5.2.3 Configuración de Socket

  2.5.2.4 Datos JSON
    A definir

2.5.3 Comprensión de Listas
  2.5.3.1 Cliente
    Comprender “planos” de la interfaz a desplegar.
    Desplegar la interfaz.

  2.5.3.2 Servidor
    Creación de “planos” para enviar al cliente.
    Manipulación de resultados del juego (puntuaciones y demás para enviar a través de JSON).

2.5.4 Extras
    Pantalla de Instrucciones

```

### 2.6 Asignación de Tareas a cada miembro del equipo.

Para más información, diríjase a: [Asignación de Tareas](https://github.com/DotsCE1103/Proyecto1_Dots/projects/2)

## 3. Diagrama de Clases.

## 4. Descripción de Estructuras de Datos Desarrolladas.
```

```
## 5. Descripción de los Algoritmos Desarrollados.
```
 
```

Equipo Desarrollador:
* **Angelo Ortiz** - *Desarrollador* - [angelortizv](https://github.com/angelortizv)
* **Iván Solís** - *Desarrollador* - [isolis2000](https://github.com/isolis2000)
* **Jonathan Esquivel** - *Desarrollador* - [jesquivel48](https://github.com/jesquivel48)


<p align="center">
<a href = ""><img src="https://www.tec.ac.cr/sites/default/files/media/branding/logo-tec.png" width="200"/>
</p>
