# Sistema de Clasificación de Compromiso de Clientes

Este proyecto consiste en el desarrollo de un programa en Python que permite analizar sesiones de clientes y clasificar su nivel de compromiso.

##  Descripción

Se utiliza una estructura tipo matriz (lista de listas) donde cada fila contiene:

- ID del cliente
- Duración de la sesión (en segundos)
- Número de clics realizados

El sistema evalúa estos datos y clasifica el compromiso en:

- **Alto**: Duración > 180 y Clics > 8
- **Bajo**: Duración < 60 o Clics < 3
- **Medio**: En cualquier otro caso

##  Tecnologías usadas

- Python 3

##  Ejecución

Ejecutar el archivo principal:

```bash
python main.py
Salida esperada

El programa genera un informe mostrando:

Cliente 101: Alto
Cliente 102: Bajo
...
Autor

Cristian Clavijo Rodríguez


---
