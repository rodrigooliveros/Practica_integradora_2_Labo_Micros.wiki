# Practica Integradora 2: Canción en 3 velocidades diferentes
* Sebastián Llanos Arroyo A01731093
* Rodrigo Emmanuel Oliveros Vazquez A01329696

En esta practica vamos a realizar un sistema basado en un microcontrolador que se desarrollara con el compilador XC8, este sistema nos permitirá instrumentar una bocina o audífonos para reproducir una canción y que conforme se reproduce la velocidad vaya aumentando. En este caso utilizaremos:
* Protoboard
* ATmega 328p
* Potenciometro
* Push Button
* Bocina

### Objetivo
El objetivo de esta practica es hacer uso de los puertos, interrupciones y timers para el desarrollo de aplicaciones de mayor complejidad donde los tiempos de respuesta son cruciales.

### Desarrollo
La practica funcionara de la siguiente manera:

a. Se agregaran al sistema las notas que sean necesarias para reproducir cada una de las melodías que se eligieron.

b. Con la ayuda de 3 push buttons se seleccionara la melodía que se desea reproducir.

c. Cada melodía tiene una duración aproximada de 20 segundos y regresar al inicio del programa para seleccionar la nueva canción.

Las frecuencias de las notas principales que utilizaremos se muestran en la siguiente imagen:
![image](https://user-images.githubusercontent.com/99905630/166972799-8a1a6faf-c193-4f48-ad4d-9472eee95b8d.png)

Donde la nota C4 será nuestra referencia (263.63Hz) para la creación de las notas.

Las canciones que escogimos para reproducir son las siguientes:
1. El tema de star wars.
2. La marcha imperial de star wars.
3. La pantera rosa.

## Esquemático de conexiones de AVR en Arduino UNO
![image](https://user-images.githubusercontent.com/99905630/155586695-a47be783-c3dd-45a1-82a0-439ecc0c0e7e.png)

## Esquemático de conexiones en físico
![photo_2022-05-10_19-44-03](https://user-images.githubusercontent.com/99905630/167747267-83d62b15-c38e-4368-aaf9-f32fa161ea5b.jpg)
![photo_2022-05-10_19-44-07](https://user-images.githubusercontent.com/99905630/167747269-4c5dbe4e-06aa-4548-bad7-db43da7b1b4a.jpg)
![photo_2022-05-10_19-43-58](https://user-images.githubusercontent.com/99905630/167747270-ba5c3ce4-017b-4098-b7eb-94e15e843b07.jpg)


### Preguntas y resultado
2. ¿Cuántos timer hicieron falta para una buena reproducción de la melodía?

Prácticamente utilizamos 1 por cada nota que se quería tocar para seguir con la secuencia de la canción que se quería reproducir. Hicimos una llamada a la interrupción por cada nota con su respectivo delay para darle duración a la nota como si se estuviera tocando en un piano.

3. Menciona algún otro problema presentado y la forma de solucionarlo

El principal problema que se presenta es que las canciones no se escuchan del todo afinadas ya que los periodos que se utilizaron en algunos casos contaban con punto decimal, y nosotros redondeamos la cifra por lo que la canción no se escucha muy afinada y en ocasiones casi no se percibe que hay un cambio de nota.

### Video

https://youtu.be/eVmyrHAZ6SY 
