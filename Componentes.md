# Componentes

- **Arduino Uno (`caminante/`):** recibe los movimientos y controla los motores mediante el controlador Adafruit.
- **ESP-01S (`esp-01s-server`):** genera los resultados aleatorios, crea la red Wi-Fi y ofrece la página para configurar y ejecutar las pruebas.
- **Programa de Python `2d_walker.py`:** recibe los resultados por Wi-Fi y los guarda en `dado_resultados.txt`.

Los programas del Arduino y del ESP-01S se encuentran en sus respectivas carpetas del repositorio.
