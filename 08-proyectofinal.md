---
layout: default
title: Proyecto Final: CNC Plotter
nav_order: 8
---

# Proyecto Final: CNC Plotter

> **Estado del proyecto: máquina armada y con prueba de funcionamiento.** En el video se observa la CNC ejecutando instrucciones mediante G-code. Esta página reúne el diseño, los componentes principales, el proceso de armado y el flujo de trabajo. No se incluyen valores de calibración como resultados finales porque todavía no están documentados.

## Introducción

Para el proyecto final construimos una **CNC Plotter cartesiana de tres ejes (X, Y y Z)**. Una máquina CNC (*Computer Numerical Control*) convierte instrucciones digitales en movimientos físicos controlados. En este caso, la herramienta es un lápiz, por lo que la máquina puede seguir trayectorias y realizar dibujos sobre una superficie.

El proyecto integra diseño mecánico, electrónica y software: primero se prepara un diseño, después se convierte en instrucciones G-code y finalmente se envía a la máquina para que ejecute los movimientos.

## 1. ¿Cómo está organizada la máquina?

La CNC tiene una estructura modular construida principalmente con **perfiles de aluminio 2020**, guías lineales y piezas auxiliares impresas en 3D. Sus tres ejes utilizan mecanismos de transmisión distintos:

- **Eje X – banda dentada:** utiliza un motor NEMA 17, una polea GT2 de 20 dientes y una banda GT2. Este sistema convierte el giro del motor en desplazamiento del carro.
- **Eje Y – husillo Acme:** utiliza un husillo T8 de 8 mm y una tuerca Acme. Al girar, el husillo desplaza el eje de forma lineal.
- **Eje Z – piñón y cremallera:** un engrane se desplaza sobre una cremallera para subir o bajar el soporte del lápiz. Estas piezas se fabricaron mediante impresión 3D.

Las **guías lineales** mantienen los carros alineados y limitan su movimiento a una trayectoria recta. No generan el desplazamiento por sí mismas: esa función corresponde a la banda, el husillo o el sistema de piñón-cremallera, según el eje.

## 2. Electrónica y control

El sistema electrónico recibe las instrucciones y las convierte en señales para mover los motores. Sus componentes principales son:

| Componente | Función |
|---|---|
| Arduino UNO | Ejecuta el firmware de control |
| CNC Shield V3 | Conecta el Arduino con los drivers y motores |
| Drivers A4988 | Controlan la corriente y los pasos de los motores |
| Motores NEMA 17 | Producen el movimiento de los ejes |
| Fuente de alimentación | Suministra energía al sistema de motores |

El firmware utilizado es **GRBL 1.1**, que interpreta los comandos de movimiento. La conexión con la computadora se realiza por USB y **OpenBuilds CONTROL** funciona como *sender*: permite conectarse a la máquina, mover los ejes manualmente, enviar comandos y ejecutar archivos G-code.

## 3. Del diseño digital al movimiento

El flujo de trabajo general es:

1. **Preparar el diseño:** crear o seleccionar una imagen, dibujo o trayectoria.
2. **Generar las trayectorias:** utilizar una herramienta CAD/CAM o FabModules para convertir el diseño en recorridos que pueda seguir la máquina.
3. **Exportar el G-code:** guardar las instrucciones en un archivo, por ejemplo con extensión `.nc`.
4. **Abrirlo en OpenBuilds CONTROL:** conectar la CNC, cargar el archivo y revisar la vista previa.
5. **Ejecutar:** establecer el origen de trabajo y correr el programa, observando el movimiento de los ejes.

### ¿Qué es el G-code?

El G-code es un conjunto de instrucciones que indica a la máquina cómo moverse. Algunos comandos básicos son:

- `G21`: trabajar en milímetros.
- `G90`: utilizar coordenadas absolutas.
- `G0`: realizar un movimiento rápido de posicionamiento.
- `G1`: realizar un movimiento lineal con avance controlado.
- `M30`: indicar el final del programa.

Por ejemplo, un archivo puede indicar que la herramienta se coloque en una posición, trace una trayectoria y después se levante para terminar el dibujo.

### Uso de FabModules

FabModules permite convertir una imagen PNG, normalmente preparada en blanco y negro, en trayectorias y después en G-code. Para un dibujo sencillo, el proceso consiste en cargar la imagen, ajustar su tamaño, configurar los parámetros de generación de trayectorias y exportar el archivo `.nc`. Ese archivo se abre posteriormente en OpenBuilds CONTROL para revisarlo y ejecutarlo.

## 4. Calibración

Para que la máquina recorra distancias reales que correspondan con las indicadas en el G-code, es necesario calibrar los **steps/mm** de cada eje. Este parámetro indica cuántos pasos del motor necesita GRBL para desplazar un eje un milímetro.

El cálculo depende del motor, el microstepping del driver y el mecanismo de transmisión. Por eso no se utiliza necesariamente el mismo valor en X, Y y Z. Después del cálculo inicial, se puede enviar un movimiento de prueba, medir cuánto se desplazó realmente el eje y corregir el valor:

`steps/mm nuevo = steps/mm actual × (distancia indicada / distancia medida)`

También deben ajustarse con cuidado las velocidades y aceleraciones. Si son demasiado altas, los motores pueden perder pasos o la estructura puede vibrar. Los valores definitivos deben obtenerse mediante pruebas en la máquina; por eso no se presentan aquí cifras como si ya fueran la calibración final.

## 5. Proceso de armado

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

## 6. Prueba de funcionamiento

En el siguiente video se observa la máquina en funcionamiento mientras ejecuta las instrucciones del código. Es la prueba práctica de que el sistema de control recibe el programa y lo transforma en movimiento coordinado de los ejes.

<video controls playsinline preload="metadata" width="100%" class="project-video">
  <source src="{{ '/proyectovideo.mp4' | relative_url }}" type="video/mp4">
  Tu navegador no puede reproducir este video.
</video>

## Lo que integra este proyecto

Este trabajo reúne varias áreas de la mecatrónica: diseño y ensamble mecánico, transmisión de movimiento, motores a pasos, electrónica de control, firmware y programación mediante G-code. Lo más importante fue entender cómo se conectan esas partes: un diseño digital se convierte en instrucciones y, finalmente, en el movimiento real de una máquina.

## Recursos de referencia

- [Manual de uso y documentación de la CNC](https://hubergiron.github.io/cnc/)
- [Arquitectura general de una CNC](https://hubergiron.github.io/cnc/arquitectura-general/)
- [Motores y mecanismos de transmisión](https://hubergiron.github.io/cnc/motores-y-mecanismos/)
- [Diseño mecánico de esta CNC](https://hubergiron.github.io/cnc/diseno-mecanico-cnc/)
- [Hardware y conexiones](https://hubergiron.github.io/cnc/hardware/)
- [Software: GRBL y OpenBuilds](https://hubergiron.github.io/cnc/software/)
- [Calibración](https://hubergiron.github.io/cnc/calibracion/)
- [Primer archivo G-code](https://hubergiron.github.io/cnc/primer-gcode/)
- [Flujo de trabajo con FabModules](https://hubergiron.github.io/cnc/flujo-fabmodules/)
