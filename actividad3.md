# 💡 Actividad 3

### COLORFUL LIGHT y WHEEL COLOR con ESP32-S3 WROOM/WROVER

#### Objetivo

Aprender a controlar un LED RGB de ánodo común mediante señales PWM (modulación por ancho de pulso) utilizando la placa ESP32-S3 WROOM / WROVER. En esta actividad trabajaremos con la generación de colores básicos y aleatorios (**COLORFUL LIGHT**) y con transiciones suaves de color tipo arcoíris (**WHEEL COLOR**), comprobando cómo variar la intensidad de los canales rojo, verde y azul.

---

## 1. COLORFUL LIGHT (Control RGB)

#### Materiales

- Placa ESP32-S3 WROOM / WROVER.
- Freenove ESP32 GPIO Extension Board.
- Protoboard.
- Un LED RGB (de ánodo común).
- Tres resistencias de 220 Ω.
- Cables jumper.
- Cable USB.

#### Procedimiento

Primero, conectamos la placa ESP32 al GPIO Extension Board sobre la protoboard y colocamos el LED RGB junto con las tres resistencias de protección de 220 Ω (una por cada pin de color: Rojo, Verde y Azul).

A continuación, conectamos el pin común del LED RGB a la alimentación (`3.3V` o `5V` según el montaje de ánodo común) y los pines de color a los pines GPIO configurados en el código (`19`, `18` y `5` en el modelo WROVER, o `38`, `39` y `40` en el ESP32-S3).

Una vez montado el circuito, conectamos la placa al ordenador mediante USB, seleccionamos la placa correspondiente en Arduino IDE y cargamos los programas.

#### Funcionamiento

El LED RGB integra tres diodos internos (Rojo, Verde y Azul) que se controlan mediante canales PWM (`ledcWrite`). Al tratarse de un LED de **ánodo común**, el encendido funciona con lógica inversa (`255 - valor`):

- Un valor de `255` en el código envía nivel `LOW` (0) al pin, encendiendo ese color al máximo.
- Un valor de `0` envía nivel `HIGH` (255), manteniendo ese color apagado.
- En el modo **Luz Verde Fija** (`GreenLight`), se activa únicamente el canal verde (`0, 255, 0`).
- En el modo **Colores Aleatorios** (`ColorfulLight`), la función `random(0, 256)` genera combinaciones nuevas cada `200 ms`.

#### Código

##### A. Luz Verde Fija (`GreenLight.ino`)

```cpp
const byte ledPins[] = {19, 18, 5}; // Pines R, G, B (ESP32 WROVER)
const byte chns[] = {0, 1, 2};      // Canales PWM
int red, green, blue;

void setup() {
  for (int i = 0; i < 3; i++) {
    ledcAttachChannel(ledPins[i], 1000, 8, chns[i]);
  }
}

void loop() {
  red = 0;
  green = 255;
  blue = 0;

  setColor(red, green, blue);
  delay(200);
}

void setColor(byte r, byte g, byte b) {
  ledcWrite(ledPins[0], 255 - r); // Ánodo común: nivel bajo enciende el LED
  ledcWrite(ledPins[1], 255 - g);
  ledcWrite(ledPins[2], 255 - b);
}
```

##### B. Colores Aleatorios (`ColorfulLight.ino` / `Sketch_05.1_RandomColorLight.ino`)

```cpp
// Usar {19, 18, 5} para ESP32 WROVER o {38, 39, 40} para ESP32-S3 Dev Module
const byte ledPins[] = {19, 18, 5}; 
const byte chns[] = {0, 1, 2};
int red, green, blue;

void setup() {
  for (int i = 0; i < 3; i++) {
    ledcAttachChannel(ledPins[i], 1000, 8, chns[i]);
  }
}

void loop() {
  red = random(0, 256);
  green = random(0, 256);
  blue = random(0, 256);
  setColor(red, green, blue);
  delay(200);
}

void setColor(byte r, byte g, byte b) {
  ledcWrite(ledPins[0], 255 - r);
  ledcWrite(ledPins[1], 255 - g);
  ledcWrite(ledPins[2], 255 - b);
}
```

**Importante:** El montaje debe utilizar los GPIO indicados en el programa. Si se cambia entre la placa WROVER (`19, 18, 5`) y la ESP32-S3 (`38, 39, 40`), hay que actualizar los números en `ledPins[]`.

#### Comprobaciones

1. Comprobar que en el programa `GreenLight` el LED se mantiene encendido de color verde fijo.
2. Cargar `ColorfulLight` y verificar que el LED cambia de color aleatoriamente cada 200 ms.
3. Confirmar que el brillo de los tres canales es uniforme gracias a las resistencias de 220 Ω.

![Montaje LED Verde Fijo](.gitbook/assets/led_verde.jpg)
![Montaje LED Color Amarillo](.gitbook/assets/led_amarillo.jpg)
![Demostración Colorful Light GIF](.gitbook/assets/colorful_light.gif)

---

## 2. WHEEL COLOR (Efecto Gradient / Arcoíris)

#### Materiales

- Se utiliza exactamente el mismo montaje y componentes de la sección anterior (Placa ESP32, GPIO Extension Board, Protoboard, LED RGB, 3 resistencias de 220 Ω y cables jumper).

#### Procedimiento

Para realizar esta segunda parte, mantenemos el circuito anterior sin modificar ninguna conexión física.

Abrimos el sketch en Arduino IDE con la función de degradado `wheelColor()`, verificamos que los pines PWM coinciden con nuestro montaje y subimos el nuevo programa a la placa.

#### Funcionamiento

El objetivo de esta práctica es conseguir una transición fluida (*gradient*) que recorra todo el espectro de colores de forma continua, evitando los saltos bruscos del modo aleatorio.

La función `wheelColor(int pos)` recibe un índice entre `0` y `1535` y calcula progresivamente la mezcla RGB de 24 bits:

- **0 a 255:** Transición de Rojo a Amarillo (aumenta el Verde).
- **256 a 511:** Transición de Amarillo a Verde (disminuye el Rojo).
- **512 a 767:** Transición de Verde a Cian (aumenta el Azul).
- **768 a 1023:** Transición de Cian a Azul (disminuye el Verde).
- **1024 a 1279:** Transición de Azul a Magenta (aumenta el Rojo).
- **1280 a 1535:** Transición de Magenta a Rojo (disminuye el Azul).

Al ejecutar el bucle con pausas cortas (`delay(10)`), el ojo humano percibe un efecto arcoíris continuo y suave.

#### Código

El siguiente bloque muestra la función encargada de calcular el degradado cromático:

```cpp
// Convierte una posición (0..1535) en un color RGB suave de 24 bits (0xRRGGBB)
long wheelColor(int pos) {
  pos = pos % 1536;
  int r = 0, g = 0, b = 0;

  if (pos < 256) {
    // Rojo -> Amarillo (sube Verde)
    r = 255;
    g = pos;
    b = 0;
  } else if (pos < 512) {
    // Amarillo -> Verde (baja Rojo)
    r = 255 - (pos - 256);
    g = 255;
    b = 0;
  } else if (pos < 768) {
    // Verde -> Cian (sube Azul)
    r = 0;
    g = 255;
    b = pos - 512;
  } else if (pos < 1024) {
    // Cian -> Azul (baja Verde)
    r = 0;
    g = 255 - (pos - 768);
    b = 255;
  } else if (pos < 1280) {
    // Azul -> Magenta (sube Rojo)
    r = pos - 1024;
    g = 0;
    b = 255;
  } else {
    // Magenta -> Rojo (baja Azul)
    r = 255;
    g = 0;
    b = 255 - (pos - 1280);
  }

  return ((long)r << 16) | ((long)g << 8) | b;
}
```

#### Comprobaciones

1. Comprobar que el LED realiza transiciones suaves sin parpadeos bruscos.
2. Verificar que pasa por todos los colores del espectro (rojo, amarillo, verde, cian, azul y magenta).
3. Comprobar que el ciclo se repite de forma infinita y fluida.

![Demostración Wheel Color Gradient GIF](.gitbook/assets/wheel_color.gif)

---

## 3. DIAGRAMAS LÓGICOS

#### Diagrama lógico de COLORFUL LIGHT

```text
[Inicio] ──> [Configurar canales PWM (R, G, B)] ──> [Generar color fijo o random(0,256)] ──> [Escribir PWM invertido (255 - color)] ──> [Esperar 200ms] ──┐
                                                              ▲                                                                                       │
                                                              └───────────────────────────────────────────────────────────────────────────────────────┘
```

#### Diagrama lógico de WHEEL COLOR

```text
[Inicio] ──> [Configurar canales PWM] ──> [Incrementar posición (0..1535)] ──> [Calcular RGB en wheelColor(pos)] ──> [Actualizar LED] ──> [Esperar 10ms] ──┐
                                                      ▲                                                                                                    │
                                                      └────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Conclusión

Con estas prácticas hemos aprendido a controlar salidas analógicas simuladas mediante señales PWM en la placa ESP32-S3 WROOM / WROVER para manejar un LED RGB.

En **COLORFUL LIGHT** hemos comprobado cómo funciona un LED de ánodo común y cómo generar tanto colores puros como combinaciones aleatorias mediante `random()` y `ledcWrite()`.

En **WHEEL COLOR** hemos aplicado algoritmos de interpolación cromática para crear degradados suaves (*gradients*), comprendiendo cómo la variación gradual de los tres canales primarios permite reproducir todo el espectro de luz visible.
