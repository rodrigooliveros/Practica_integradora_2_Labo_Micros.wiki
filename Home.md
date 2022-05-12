# Practica Integradora 2: Canción en 3 velocidades diferentes
* Sebastián Llanos Arroyo A01731093
* Rodrigo Emmanuel Oliveros Vazquez A01329696

En esta practica vamos a realizar un sistema basado en un microcontrolador que se desarrollara con el compilador XC8, este sistema nos permitirá instrumentar una bocina o audífonos para reproducir una canción y que conforme se reproduce la velocidad vaya aumentando. En este caso utilizaremos:
* Protoboard
* ATmega 328p
* Potenciometro
* Bocina

### Objetivo
El objetivo de esta practica es hacer uso de los puertos, interrupciones y timers para el desarrollo de aplicaciones de mayor complejidad donde los tiempos de respuesta son cruciales.

### Desarrollo
La practica funcionara de la siguiente manera:

a. Se agregaran al sistema las notas que sean necesarias para reproducir cada una de las melodías que se eligieron.

b. Teniendo la lista de notas y sus tiempos se procedará a modificar dichos tiempos de cada nota para modificar la velocidad de la canción.

c. Cada melodía se refiere directamente de la anterior realizando un loop donde la de mayor tiempo es la primera en sonar y la más rápida la última.

Las frecuencias de las notas principales que utilizaremos se muestran en la siguiente imagen:
![image](https://user-images.githubusercontent.com/99905630/166972799-8a1a6faf-c193-4f48-ad4d-9472eee95b8d.png)

Donde la nota C4 será nuestra referencia (263.63Hz) para la creación de las notas.

La canción que escogimos para reproducir es la siguiente:
1. El tema de star wars.

## Esquemático de conexiones de AVR en Arduino UNO
![image](https://user-images.githubusercontent.com/99905630/155586695-a47be783-c3dd-45a1-82a0-439ecc0c0e7e.png)

## Esquemático de conexiones en físico
![photo_2022-05-10_19-44-03](https://user-images.githubusercontent.com/99905630/167747267-83d62b15-c38e-4368-aaf9-f32fa161ea5b.jpg)
![photo_2022-05-10_19-44-07](https://user-images.githubusercontent.com/99905630/167747269-4c5dbe4e-06aa-4548-bad7-db43da7b1b4a.jpg)
![photo_2022-05-10_19-43-58](https://user-images.githubusercontent.com/99905630/167747270-ba5c3ce4-017b-4098-b7eb-94e15e843b07.jpg)


### Preguntas y resultado
1. ¿Cómo se definen los elementos que determinan las 3 diferentes velocidades de reproducción de melodía?

   Cada velocidad está definida por un tiempo de respuesta al que denominamos pausa, se cambia dicho valor de pausa para poder incrementar o decrementar la velocidad de la melodía.

2. Presenta el diagrama de flujo del programa desarrollado

![image](https://user-images.githubusercontent.com/99905630/168175284-a46d08a6-108b-44a8-95b7-a58bdeb28831.png)

### Video

https://youtu.be/JfPk4ujvtHg