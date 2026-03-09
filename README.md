# ESP32 Button Interrupt Counter

Este proyecto muestra cómo utilizar **interrupciones en un ESP32 con Arduino** para detectar pulsaciones de un botón y contar cuántas veces se ha presionado.

El programa utiliza una **rutina de interrupción (ISR)** que se ejecuta cada vez que se detecta una pulsación en el pin del botón.

---

## Funcionamiento

1. Se define una estructura `Button` que almacena:
   - El **pin del botón**
   - El **número de pulsaciones**
   - Si el botón ha sido presionado

2. Se configura una **interrupción en el pin 18**.

3. Cada vez que se presiona el botón:
   - Se ejecuta la función `isr()`
   - Se incrementa el contador de pulsaciones
   - Se marca el botón como presionado

4. En el `loop()`:
   - Se muestra por el **Monitor Serie** cuántas veces se ha pulsado el botón.

5. Después de **1 minuto**, la interrupción se desactiva automáticamente usando `detachInterrupt()`.

---

## Código

```cpp
#include <Arduino.h>

struct Button {
 const uint8_t PIN;
 uint32_t numberKeyPresses;
 bool pressed;
};

Button button1 = {18, 0, false};

void IRAM_ATTR isr() {
 button1.numberKeyPresses += 1;
 button1.pressed = true;
}

void setup() {
 Serial.begin(115200);
 pinMode(button1.PIN, INPUT_PULLUP);
 attachInterrupt(button1.PIN, isr, FALLING);
}

void loop() {
 if (button1.pressed) {
  Serial.printf("Button 1 has been pressed %u times\n",
  button1.numberKeyPresses);
  button1.pressed = false;
 }

 // Detach Interrupt after 1 Minute
 static uint32_t lastMillis = 0;
 if (millis() - lastMillis > 60000) {
  lastMillis = millis();
  detachInterrupt(button1.PIN);
  Serial.println("Interrupt Detached!");
 }
}
