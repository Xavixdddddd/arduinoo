# Actividad 3 — Control de LED RGB y Luz Degradada (ESP32 / Wrover)

> **Módulo:** Optativo Arduino · **Ciclo Formativo de Grado Medio en SMX** · **Modalidad:** Presencial  
> **Objetivo general:** Utilizar la placa Arduino (ESP32 / Wrover) para aprender a manipular las señales y funciones asociadas al color RGB, comprender el funcionamiento de `random()` y aplicar el concepto de gradiente cromático.

---

## Tabla de contenidos

- [Introducción y planteamiento técnico](#introducción-y-planteamiento-técnico)
- [Parte 1: LED RGB (Proyectos 5.1 y 5.2)](#parte-1-led-rgb-proyectos-51-y-52)
  - [1.1 Random Color Light (Proyecto 5.1)](#11-random-color-light-proyecto-51)
  - [1.2 RGB LED Controlado (Proyecto 5.2)](#12-rgb-led-controlado-proyecto-52)
- [Parte 2: LED Gradiente (Proyecto 5.3)](#parte-2-led-gradiente-proyecto-53)
  - [2.1 Luz de Color Degradado](#21-luz-de-color-degradado)
- [Tabla resumen comparativa de los tres proyectos](#tabla-resumen-comparativa-de-los-tres-proyectos)

---

## Introducción y planteamiento técnico

En esta práctica trabajamos con una placa **ESP32 / Wrover** acoplada a una *GPIO Extension Board* y un LED RGB para explorar tres formas progresivas de gestionar el color:

1. **Generación aleatoria de colores** (Proyecto 5.1): cambios periódicos y no predecibles en los canales Rojo, Verde y Azul.
2. **Control preciso de color** (Proyecto 5.2): asignación intencionada de intensidades por canal para obtener tonos concretos o acotar gamas cromáticas.
3. **Transiciones en degradado** (Proyecto 5.3): variación suave y continua de los valores de color a lo largo del tiempo mediante estructuras de recorrido cromático y modulación por ancho de pulso (PWM / LEDC).

> **Nota de mapeo de pines:** En este montaje se emplean los pines **4, 0 y 2** de la *Extension Board* para los canales RGB, sustituyendo los pines **40, 39 y 38** que aparecen en el ejemplo original de referencia.

---

## Parte 1: LED RGB (Proyectos 5.1 y 5.2)

### 1.1 Random Color Light (Proyecto 5.1)

#### Materiales necesarios

* Placa **ESP32 / Wrover**
* **GPIO Extension Board** para facilitar el acceso y cableado de los pines
* **LED RGB de 4 pines** (con pin común y tres terminales independientes para Rojo, Verde y Azul)
* **Resistencias limitadoras de corriente** adecuadas para cada canal del LED
* **Cables *jumper*** (macho-hembra / macho-macho según el conexionado) y **cable USB** para alimentación y carga del *sketch*

#### Procedimiento y conexión paso a paso

1. **Acoplamiento de la placa:** Encaja con cuidado la placa ESP32 / Wrover sobre la *Extension Board*, verificando la orientación de las filas de pines para no doblar ninguno.
2. **Identificación de patillas del LED RGB:** Localiza el terminal más largo del LED RGB (habitualmente el pin común —cátodo común o ánodo común según el encapsulado—) y los tres terminales correspondientes a **R (Red)**, **G (Green)** y **B (Blue)**.
3. **Cableado a la *Extension Board*:** Conecta cada canal a través de su resistencia correspondiente a los pines asignados (**4, 0 y 2**) y conecta el pin común según corresponda al circuito.
4. **Configuración en código y prueba:** Declara los pines `4`, `0` y `2` en el arreglo `ledPins[]`, compila el programa en el entorno de desarrollo y súbelo a la placa para comprobar la secuencia aleatoria de colores.

#### Captura del código en Arduino IDE (Proyecto 5.1)

![Código Arduino IDE - Proyecto 5.1: Random Color Light](Primero.png)

#### Montaje físico y prueba en vídeo (Proyecto 5.1)

![Montaje físico del LED RGB en protoboard con ESP32 WROOM](RGB.jpeg)

* **Clip de prueba RGB (`rgb.gif.gif`):** Muestra el LED RGB encendido en un tono amarillo-verdoso sobre el montaje en protoboard conectado al ESP32 WROOM y la *Extension Board*.

#### Código de referencia (Pines 4, 0 y 2)

```cpp
const int ledPins[] = {4, 0, 2}; // Pin 4: Rojo (R), Pin 0: Verde (G), Pin 2: Azul (B)

void setup() {
  for (int i = 0; i < 3; i++) {
    pinMode(ledPins[i], OUTPUT);
  }
  randomSeed(analogRead(0));
}

void setColor(int red, int green, int blue) {
  analogWrite(ledPins[0], red);
  analogWrite(ledPins[1], green);
  analogWrite(ledPins[2], blue);
}

void loop() {
  int red = random(0, 256);
  int green = random(0, 256);
  int blue = random(0, 256);
  setColor(red, green, blue);
  delay(500);
}
