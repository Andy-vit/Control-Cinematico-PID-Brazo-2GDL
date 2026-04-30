# Control Cinemático y PID para Brazo Robótico (2 GDL)

## Descripción y Autoría
Este repositorio contiene el desarrollo del software de control para un brazo robótico articulado de dos grados de libertad. 

**Nota de autoría:** El diseño y construcción física del brazo pertenece a un proyecto de investigación académica (tesis) de la universidad. Mi contribución principal en este proyecto fue el **desarrollo integral del sistema de control**, la programación de los microcontroladores y la implementación de los algoritmos necesarios para lograr movimientos precisos y tareas de dibujo.

## Funcionalidades Técnicas
* **Cinemática Directa e Inversa:** Implementación de modelos matemáticos para determinar la posición del efector final y los ángulos necesarios de cada articulación.
* **Control PID:** Sintonización de lazos de control para motores DC con encoders diferenciales, garantizando estabilidad y precisión en el seguimiento de trayectorias.
* **Procesamiento de Trayectorias:** Algoritmos para la ejecución de dibujos y figuras geométricas complejas.

## Tecnologías Utilizadas
* **Microcontrolador:** Esp-32
* **Actuadores:** Motores DC con Encoders Diferenciales.
* **Entorno de Desarrollo:** Arduino IDE.
  <img width="514" height="734" alt="brazo_rob" src="https://github.com/user-attachments/assets/37f4fd91-f300-4901-91de-bc3da2ff053a" />


## Demostración
https://github.com/user-attachments/assets/f01f0348-f543-465d-96fe-2cdac54cb981



## Contenido del Repositorio
* `src/`: Código fuente del controlador.
* `calculos/`: Esquemas de conexión y notas sobre los cálculos de cinemática.
