# Funcionamiento

El ESP-01S genera valores aleatorios entre `0` y `3`. Cada valor representa un movimiento:

- `0`: avanzar.
- `1`: girar a la derecha.
- `2`: retroceder.
- `3`: girar a la izquierda.

El ESP-01S envía los valores al Arduino por comunicación serial y al computador por Wi-Fi. El Arduino usa cada valor para controlar los motores; el programa de Python guarda los resultados recibidos.
