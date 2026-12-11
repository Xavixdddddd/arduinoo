---
description: >-
  💡 Actividad 2 PIN BUTTON y TOGGLE LAMP con ESP32-S3 WROOM Objetivo  Aprender
  a controlar una entrada y una salida digital utilizando la placa ESP32-S3
  WROOM. En esta actividad trabajaremos con un bot
---

# 💡 Actividad 2

### PIN BUTTON y TOGGLE LAMP con ESP32-S3 WROOM/WROVER

#### Objetivo

Aprender a controlar una entrada y una salida digital utilizando la placa ESP32-S3 WROOM. En esta actividad trabajaremos con un botón (PIN BUTTON) y un LED (TOGGLE LAMP), comprobando cómo podemos controlar el encendido y apagado de una luz mediante una acción física.

***

## 1. PIN BUTTON

#### Materiales

* Placa ESP32-S3 WROOM.
* GPIO Extension Board.
* Protoboard.
* Un pulsador.
* Cables jumper.
* Cable USB.

#### Procedimiento

Primero, conectamos la placa ESP32-S3 WROOM al GPIO Extension Board y colocamos los componentes necesarios en la protoboard.

A continuación, conectamos el pulsador a un pin GPIO de la placa, que utilizaremos como entrada digital. Configuramos este pin para detectar cuándo se pulsa el botón y cuándo se deja de pulsar.

Una vez montado el circuito, conectamos la placa al ordenador mediante USB y cargamos el programa correspondiente.\
\
**CODIGO**

<figure><img src=".gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

#### Funcionamiento

El pulsador permite enviar una señal digital a la ESP32-S3.

* Cuando no pulsamos el botón, la entrada permanece en estado HIGH.
* Cuando pulsamos el botón, la entrada cambia a estado LOW.
* Al soltarlo, vuelve a su estado inicial.

De esta manera, podemos detectar las acciones del usuario mediante una entrada digital.

#### Comprobaciones

1. Comprobar que el programa reconoce cuándo se pulsa el botón.
2.

    Verificar que el estado cambia al dejar de pulsarlo.
3. Comprobar que las conexiones están correctamente realizadas.![](.gitbook/assets/pin.gif)
4.

    <figure><img src=".gitbook/assets/pin (1).jpg" alt=""><figcaption></figcaption></figure>

***

## 2. TOGGLE LAMP

#### Materiales

* Placa ESP32-S3 WROOM.
* GPIO Extension Board.
* Protoboard.
* Un LED.
* Una resistencia de 220 Ω.
* Un pulsador.
* Cables jumper.
* Cable USB.

#### Procedimiento

Para realizar esta práctica, utilizamos el circuito anterior y añadimos un LED con su correspondiente resistencia para controlar su encendido y apagado.

Conectamos el LED a un pin GPIO configurado como salida digital y el pulsador a otro pin GPIO configurado como entrada.

Después, cargamos el programa en la ESP32-S3 WROOM.

#### Funcionamiento

El objetivo de esta práctica es conseguir que el LED cambie de estado cada vez que pulsamos el botón.

* Primera pulsación: el LED se enciende.
* Segunda pulsación: el LED se apaga.
* Tercera pulsación: el LED vuelve a encenderse.
* Cuarta pulsación: el LED vuelve a apagarse.

Este funcionamiento se conoce como _Toggle Lamp_, ya que cada pulsación alterna el estado de la lámpara entre encendido y apagado.

#### Código

El siguiente programa permite controlar el LED mediante un pulsador:

cpp\
![](<.gitbook/assets/Captura de pantalla 2026-11-27 185122.png>)

**Importante:** El montaje debe utilizar los GPIO indicados en el programa. Si se utilizan otros pines, hay que modificar sus números en el código.

#### Comprobaciones

1. Pulsar el botón y comprobar que el LED se enciende.
2. Volver a pulsarlo y comprobar que el LED se apaga.
3. Repetir varias veces para verificar que alterna correctamente.
4. Comprobar que el LED no cambia de estado sin pulsar el botón.

<figure><img src=".gitbook/assets/lamp.jpg" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/lamp (1).gif" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/lamp.gif" alt=""><figcaption></figcaption></figure>

***

## 3. DIAGRAMAS LÓGICOS

#### Diagrama lógico de PIN BUTTON

<figure><img src=".gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

#### Diagrama lógico de TOGGLE LAMP

Usan el mismo diagrama logico, solo que cambia como interactua el hardware

<figure><img src=".gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

***

## 4. Conclusión

Con estas prácticas hemos aprendido a utilizar las entradas y salidas digitales de la placa ESP32-S3 WROOM.

En PIN BUTTON hemos comprobado cómo detectar la pulsación de un botón mediante una entrada GPIO.

En TOGGLE LAMP hemos aplicado ese conocimiento para controlar un LED, consiguiendo que cada pulsación cambie su estado entre encendido y apagado.

Estas actividades nos han permitido comprender mejor la comunicación entre los componentes electrónicos y la placa, así como la utilidad de las funciones `pinMode()`, `digitalRead()` y `digitalWrite()`.

<br>
