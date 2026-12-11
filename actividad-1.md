---
description: Prácticas de Blink, LED y semáforo con ESP32-S3 WROOM.
---

# 💡 Actividad 1

##

<figure><img src=".gitbook/assets/Gemini_Generated_Image_gdritvgdritvgdri.jpg" alt=""><figcaption></figcaption></figure>

## Blink, LED y semáforo

> **Objetivo:** controlar el parpadeo de LED con una placa ESP32-S3 WROOM.

Trabajarás el capítulo 0, **Blink**, y el capítulo 1, **LED**, del manual de referencia.

### Entrega

Publica la realización de las prácticas 1 y 2 en GitHub, como artículos de blog. La entrega es en el día.

El archivo final debe estar en PDF y seguir el formato `M05UF1AX_NombreApellido.PDF`.

{% hint style="warning" %}
Desconecta la placa ESP32-S3 WROOM antes de construir o modificar cualquier circuito.
{% endhint %}

### Capítulo 0: Blink

#### Materiales

* Placa ESP32-S3 WROOM.
* Cable USB.

Conecta la placa al ordenador mediante USB. En Arduino IDE 2.0.0, selecciona **Tools → Upload Mode → USB-OTG CDC (TinyUSB)**. Después, selecciona el puerto serie asignado a la placa.

Carga el ejemplo Blink y verifica que compila y se sube correctamente.

#### Investigación

**1. Resolver incidencias durante la carga**

Comprueba que el cable USB transmite datos. Después, selecciona el puerto correcto en Arduino IDE. Verifica también el modo de carga **USB-OTG CDC (TinyUSB)**. Si el problema continúa, desconecta y vuelve a conectar la placa.

**2. LED azul de la placa**

El LED azul es un indicador integrado en la placa. El programa Blink puede encenderlo y apagarlo. Cuando parpadea, indica que la placa está ejecutando el programa cargado.

**3. `setup()` y `loop()`**

`setup()` se ejecuta una sola vez al encender o reiniciar la placa. Se utiliza para preparar el programa.

`loop()` se ejecuta después de `setup()`. Se repite continuamente mientras la placa tiene alimentación. Aquí se colocan las acciones que deben repetirse, como encender y apagar un LED.

**4. `#define LED_BUILTIN 2`**

Esta línea asigna el nombre `LED_BUILTIN` al pin número 2. Así, el programa puede usar un nombre fácil de entender en lugar de repetir el número del pin.

**5. `delay(1000)`**

Esta instrucción detiene el programa durante 1.000 milisegundos, es decir, un segundo. En Blink, permite que el LED permanezca encendido o apagado durante ese tiempo.

**6. Consultar cada función**

Consulta la referencia de Arduino para conocer qué hace cada función y los valores que acepta. Por ejemplo, revisa `pinMode()`, `digitalWrite()` y `delay()`.

Consulta la [referencia de Arduino](https://www.arduino.cc/reference/en/) para documentar las respuestas.

### Práctica 1: LED

#### Materiales

* Placa ESP32-S3 WROOM y GPIO Extension Board.
* Protoboard.
* Un LED, una resistencia y cables jumper.

Construye el circuito con el LED conectado a GPIO2, siguiendo el diagrama del manual. El LED se enciende con un nivel alto en GPIO2. Se apaga con un nivel bajo.

Carga el programa Blink y comprueba el parpadeo.\
<br>

<figure><img src=".gitbook/assets/BLINK.gif" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/BLINK CODE PNG.png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/BLINK PNG (1).jpg" alt=""><figcaption></figcaption></figure>

#### Comprobaciones

1. Mueve el jumper conectado al pin 2 al pin de 5 V. Describe qué ocurre con el LED.
2. Conecta los jumpers a GND y al polo positivo. Describe qué ocurre con el LED.

### Práctica 2: Semáforo

#### Materiales

* Placa ESP32-S3 WROOM y GPIO Extension Board.
* Protoboard y tres cables jumper.
* Un LED rojo, uno amarillo y uno verde de 3 mm.
* Tres resistencias de 220 Ω.

Diseña un prototipo de semáforo. Las luces deben parpadear de forma intermitente. No pueden encenderse a la vez.

1. Elabora el diagrama del circuito en Draw.io.
2. Crea el programa necesario para controlar el semáforo.
3. Construye el circuito en la protoboard.
4. Graba un vídeo personal del funcionamiento y súbelo a GitHub.

<figure><img src=".gitbook/assets/SEMAFORO.gif" alt=""><figcaption></figcaption></figure>

### Codigo

<figure><img src=".gitbook/assets/Captura de pantalla 2026-11-13 200137.png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/SEMAFORO PNG.jpg" alt=""><figcaption></figcaption></figure>

###

### Criterios de evaluación

* Respuestas completas y bien desarrolladas.
* Documento cuidado y sin faltas de ortografía.
* Webgrafía incluida.
* Trabajo original.

Se descuenta un punto por cada día de retraso.

<figure><img src=".gitbook/assets/Captura de pantalla 2026-11-18 184438.png" alt=""><figcaption></figcaption></figure>

**Diagramas Logicos**\
El de la izquierda es el de el BLINK\
El de la derecha le pertenece al SEMAFORO
