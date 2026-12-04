---
layout: default
title: Proyecto Final: CNC Plotter
nav_order: 8
---

# Proyecto Final: CNC Plotter

> **Estado del proyecto: máquina armada y con prueba de funcionamiento.** En el video se observa la CNC ejecutando instrucciones mediante G-code. Esta página reúne el diseño, los componentes principales, el proceso de armado y el flujo de trabajo. No se incluyen valores de calibración como resultados finales porque todavía no están documentados.

## Introducción

Para el proyecto final diseñamos y construimos una **CNC Plotter cartesiana de dos movimientos**. Una máquina CNC (*Computer Numerical Control*) convierte instrucciones digitales en movimientos físicos controlados. El objetivo del proyecto era que la máquina pudiera dibujar una figura sencilla: un **cuadrado**. En el diseño, los movimientos estaban planteados como X y Y; sin embargo, durante las pruebas el eje Y no respondió por un problema con sus drivers. Para completar la demostración reutilizamos el mecanismo que originalmente se había planteado como eje Z como segundo movimiento del plano.

La propuesta contemplaba una herramienta tipo plumón y dos ejes de movimiento, ambos accionados mediante husillos. También se había considerado un eje Z para subir y bajar la herramienta, pero no se construyó un sistema independiente para esa función. En la prueba final, el mecanismo previsto inicialmente como Z se aprovechó como segundo eje de dibujo debido a la falla del driver del eje Y.

## 1. ¿Cómo está organizada la máquina?

La propuesta mecánica utiliza una estructura de perfiles de aluminio 2020 y piezas diseñadas para unir los perfiles y sostener los mecanismos. En ambos ejes, **X y Y**, el movimiento lineal se obtiene mediante un husillo Acme (identificado en la lista de componentes como husillo 4A), accionado por un motor a pasos NEMA 17 y conectado mediante un acoplamiento flexible de 5 × 8 mm.

Cada eje también contempla una guía lineal para mantener el carro alineado. En la propuesta se especifican varillas cromadas de 8 mm, soportes SK8, chumaceras KP08 y rodamientos lineales. La lista de piezas distingue entre componentes comerciales y piezas que se diseñarían para impresión 3D, como soportes y partes de la estructura.

El **eje Z** aparece en el boceto general como una idea inicial para subir y bajar la herramienta. No se construyó como un tercer eje independiente: su mecanismo se reutilizó para proporcionar el segundo movimiento del dibujo cuando el eje Y presentó problemas con los drivers.

## 2. Diseño mecánico: planos y modelo CAD

Antes del armado realizamos una propuesta mecánica para definir cómo se moverían los ejes y cómo se sostendría la herramienta. Las siguientes imágenes reúnen los diagramas de los mecanismos y el modelo CAD del ensamble. **Son referencias del diseño propuesto**. El boceto general muestra la configuración inicial; durante la prueba final, el mecanismo previsto como Z se reutilizó como segundo movimiento del plano por el problema que presentó el driver del eje Y.

<div class="gallery cnc-design-gallery">
  <figure>
    <img src="{{ '/WhatsApp%20Image%202026-12-03%20at%2021.28.31.jpeg' | relative_url }}" alt="Boceto general de la CNC Plotter con los ejes X, Y y la propuesta inicial de eje Z">
    <figcaption><strong>Boceto general.</strong> Distribución propuesta de los ejes y de los mecanismos. El eje Z aparece como una idea inicial y no se incluyó en el prototipo final.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/WhatsApp%20Image%202026-12-03%20at%2021.28.31%20(1).jpeg' | relative_url }}" alt="Diagrama del mecanismo de husillo, guía lineal y motor del eje X">
    <figcaption><strong>Mecanismo del eje X.</strong> Carro, guía lineal, husillo, acoplamiento flexible y motor a pasos.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/WhatsApp%20Image%202026-12-03%20at%2021.28.32.jpeg' | relative_url }}" alt="Diagrama del mecanismo de husillo, guía lineal y mesa del eje Y">
    <figcaption><strong>Mecanismo del eje Y.</strong> La mesa se desplaza sobre una guía lineal mediante un husillo accionado por un motor a pasos.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/WhatsApp%20Image%202026-12-03%20at%2021.28.32%20(1).jpeg' | relative_url }}" alt="Modelo de la estructura de perfiles de aluminio y soportes de la CNC">
    <figcaption><strong>Estructura propuesta.</strong> Distribución de los perfiles, soportes y base para los componentes.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/WhatsApp%20Image%202026-12-03%20at%2021.28.32%20(2).jpeg' | relative_url }}" alt="Diseño del portalápiz para sujetar el plumón">
    <figcaption><strong>Portalápiz.</strong> Pieza diseñada para sujetar el plumón y mantenerlo en posición durante el trazado.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/WhatsApp%20Image%202026-12-03%20at%2021.28.32%20(3).jpeg' | relative_url }}" alt="Modelo CAD de la CNC Plotter en vista frontal y trasera">
    <figcaption><strong>Ensamble CAD.</strong> Vistas frontal y trasera del modelo digital de la máquina.</figcaption>
  </figure>
</div>

## 3. Electrónica y control

El sistema electrónico recibe las instrucciones y las convierte en señales para mover los motores. Sus componentes principales son:

| Componente | Función |
|---|---|
| Arduino UNO | Ejecuta el firmware de control |
| CNC Shield V3 | Conecta el Arduino con los drivers y motores |
| Drivers A4988 | Controlan la corriente y los pasos de los motores |
| Motores NEMA 17 | Producen el movimiento de los ejes |
| Fuente de alimentación | Suministra energía al sistema de motores |

El firmware utilizado es **GRBL 1.1**, que interpreta los comandos de movimiento. La conexión con la computadora se realiza por USB y **OpenBuilds CONTROL** funciona como *sender*: permite conectarse a la máquina, mover los ejes manualmente, enviar comandos y ejecutar archivos G-code.

## 4. Del diseño digital al movimiento

Para comprobar el funcionamiento nos enfocamos en el requisito del proyecto: **dibujar un cuadrado de 20 × 20 mm**. El eje Y presentó una falla relacionada con sus drivers, así que para realizar la prueba usamos el mecanismo que originalmente se había planteado como eje Z como segundo movimiento del plano. Por eso, el programa de prueba enviaba movimientos en X y Z, aunque mecánicamente ese segundo movimiento cumplía la función que habría tenido Y. No llegamos a utilizar FabModules ni a desarrollar un flujo de conversión de imágenes a trayectorias; esa etapa no formó parte de lo que alcanzamos a realizar. La herramienta considerada en la propuesta era un plumón sujeto a un portalápiz.

### ¿Qué es el G-code?

El G-code es un conjunto de instrucciones que indica a la máquina cómo moverse. Algunos comandos básicos son:

- `G21`: trabajar en milímetros.
- `G90`: utilizar coordenadas absolutas.
- `G0`: realizar un movimiento rápido de posicionamiento.
- `G1`: realizar un movimiento lineal con avance controlado.
- `M30`: indicar el final del programa.

En nuestro caso, el programa de prueba describía el cuadrado usando las coordenadas X y Z. La letra Z en ese código identifica el mecanismo que reutilizamos como segundo movimiento; no significa que hayamos terminado un eje Z independiente para levantar la herramienta. Esta diferencia entre el diseño inicial y la solución usada durante la prueba es importante para interpretar correctamente el código.

### Programa de prueba: cuadrado de 20 × 20 mm

Como el eje Y presentó problemas con sus drivers, se utilizó el mecanismo previsto originalmente como Z para realizar el segundo movimiento del plano. Por eso, el cuadrado se describe con coordenadas X-Z. El siguiente es el programa organizado para esa configuración:

```gcode
(Primer programa - cuadrado de 20x20 mm)
(Plano de trabajo X-Z)
(Origen: esquina inferior izquierda)
(El mecanismo Z funciona como segundo eje de dibujo)

G21                 (Trabajar en milímetros)
G90                 (Coordenadas absolutas)

G92 X0 Z0           (Establecer la posición actual como origen)

G0 X0 Z0            (Posicionarse en el origen)

G1 X20 Z0 F200      (Lado inferior: avanzar 20 mm en X)
G1 X20 Z20          (Lado derecho: avanzar 20 mm en Z)
G1 X0 Z20           (Lado superior: regresar en X)
G1 X0 Z0            (Lado izquierdo: regresar en Z)

M30                 (Fin del programa)
```

Este ejemplo supone que el plumón ya está colocado sobre la superficie y que la posición actual se establece como origen antes de iniciar. Como el mecanismo Z se reutilizó como segundo eje de dibujo, no se usa para levantar el plumón durante el trazado.

### Programa de prueba: cuadrado de 20 × 20 mm

Como el mecanismo previsto para el eje Y no respondió por un problema con sus drivers, utilizamos el mecanismo que originalmente se había planteado como eje Z para generar el segundo movimiento del dibujo. Por eso, la trayectoria se escribió en el plano **X-Z**:

```gcode
(Primer programa - cuadrado de 20x20 mm)
(Plano de trabajo X-Z)
(Origen: esquina inferior izquierda)
(El mecanismo Z funciona como segundo eje de dibujo)

G21                 (Trabajar en milímetros)
G90                 (Coordenadas absolutas)

G92 X0 Z0           (Establecer la posición actual como origen)

G1 X20 Z0 F200      (Lado inferior: avanzar 20 mm en X)
G1 X20 Z20          (Lado derecho: avanzar 20 mm en Z)
G1 X0 Z20           (Lado superior: regresar en X)
G1 X0 Z0            (Lado izquierdo: regresar al origen)

M30                 (Fin del programa)
```

El programa supone que, antes de ejecutarlo, la máquina ya está colocada en la esquina inicial y el plumón está en contacto con la superficie. `G92` asigna las coordenadas X0 y Z0 a esa posición; después, los cuatro movimientos `G1` trazan los lados del cuadrado a una velocidad de avance de 200 mm/min. No se incluye una orden para levantar el plumón porque el mecanismo Z se estaba utilizando como segundo eje de dibujo, no como un elevador independiente.

## 5. Calibración

Para que el cuadrado tenga las dimensiones indicadas en el código, los desplazamientos de los ejes deben corresponder con las distancias reales. En una CNC esto se ajusta mediante la calibración de **steps/mm**, que relaciona los pasos del motor con el desplazamiento lineal. El valor depende del motor, del microstepping del driver y del husillo utilizado.

La calibración se comprueba realizando movimientos de prueba y midiendo el recorrido. No incluimos valores numéricos porque no contamos con un registro verificado de los ajustes finales.

## 6. Proceso de armado

Estas fotografías muestran distintas etapas del montaje: el ensamble de la estructura, la colocación de soportes y mecanismos, y la integración de los motores y conexiones electrónicas.

<div class="gallery">
  <figure>
    <img src="{{ '/WhatsApp Image 2026-12-03 at 20.55.49 (1).jpeg' | relative_url }}" alt="Ensamble de la estructura de la CNC Plotter durante el armado">
    <figcaption>Ensamble de la estructura y colocación de los soportes de los ejes.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/WhatsApp Image 2026-12-03 at 20.55.49.jpeg' | relative_url }}" alt="Ajuste de una pieza de soporte en la CNC Plotter">
    <figcaption>Ajuste de una de las piezas del mecanismo durante el montaje.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/WhatsApp Image 2026-12-03 at 20.55.48.jpeg' | relative_url }}" alt="CNC Plotter ensamblada con sus ejes y motores paso a paso">
    <figcaption>Vista de la estructura con los ejes y motores instalados.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/WhatsApp Image 2026-12-03 at 20.55.48 (1).jpeg' | relative_url }}" alt="CNC Plotter ensamblada con electrónica y cableado conectado">
    <figcaption>Integración del sistema electrónico y cableado de los motores.</figcaption>
  </figure>
</div>

## 7. Prueba de funcionamiento

En el siguiente video se observa la máquina ejecutando el código de prueba. La demostración corresponde al funcionamiento que alcanzamos: dos movimientos coordinados para realizar la figura solicitada, un cuadrado. Por la falla del driver de Y, el segundo movimiento se hizo con el mecanismo originalmente planteado como Z y se controló mediante la coordenada Z del G-code.

<video controls playsinline preload="metadata" width="100%" class="project-video">
  <source src="{{ '/proyectovideo.mp4' | relative_url }}" type="video/mp4">
  Tu navegador no puede reproducir este video.
</video>

## Lo que integra este proyecto

Este trabajo reunió varias áreas de la mecatrónica: diseño mecánico, ensamble de la estructura, transmisión de movimiento mediante husillos, motores a pasos, electrónica de control y programación mediante G-code. El resultado fue un prototipo de dos movimientos pensado para trazar un cuadrado con un plumón. El diseño contemplaba los ejes X y Y, pero debido a un problema con los drivers de Y, durante la prueba reutilizamos el mecanismo previsto como Z y lo controlamos como segundo movimiento mediante la coordenada Z del G-code.

## Recursos de referencia

- [Manual de uso y documentación de la CNC](https://hubergiron.github.io/cnc/)
- [Arquitectura general de una CNC](https://hubergiron.github.io/cnc/arquitectura-general/)
- [Motores y mecanismos de transmisión](https://hubergiron.github.io/cnc/motores-y-mecanismos/)
- [Diseño mecánico de esta CNC](https://hubergiron.github.io/cnc/diseno-mecanico-cnc/)
- [Hardware y conexiones](https://hubergiron.github.io/cnc/hardware/)
- [Software: GRBL y OpenBuilds](https://hubergiron.github.io/cnc/software/)
- [Calibración](https://hubergiron.github.io/cnc/calibracion/)
- [Primer archivo G-code](https://hubergiron.github.io/cnc/primer-gcode/)
