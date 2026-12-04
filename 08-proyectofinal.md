---
layout: default
title: Proyecto Final: CNC Plotter
nav_order: 8
---

# Proyecto Final: CNC Plotter

<blockquote>
**Estado del proyecto: armado y con prueba de funcionamiento.** La máquina ya se muestra ejecutando instrucciones mediante G-code. En esta página se documentan el proceso de armado y una prueba de funcionamiento; los ajustes y la calibración que falten se podrán agregar conforme avance el proyecto.
</blockquote>

## Introducción

Para el proyecto final trabajamos en el desarrollo de una CNC Plotter de 3 ejes. Esta máquina utiliza un sistema de movimiento cartesiano que permite controlar su posición mediante motores a pasos y ejecutar instrucciones para realizar movimientos precisos.

El objetivo del proyecto fue conocer cómo funciona una máquina CNC, identificar sus componentes mecánicos y electrónicos, y comprender el proceso necesario para pasar de un diseño digital a movimientos físicos de la máquina.

## 1. Arquitectura general

La CNC utiliza una estructura cartesiana de tres ejes. Su funcionamiento se basa en el movimiento coordinado de sus motores, que permiten desplazar el mecanismo en distintas direcciones.

La máquina está formada por diferentes sistemas:

Estructura mecánica: proporciona soporte y estabilidad.

Motores a pasos: generan el movimiento de los ejes.

Mecanismos de transmisión: convierten el movimiento giratorio de los motores en desplazamiento lineal.

Sistema electrónico: controla los motores y recibe las instrucciones.

Software: permite enviar y ejecutar los comandos de movimiento.

## 2. Motores y mecanismos de transmisión

Los motores a pasos son los encargados de generar el movimiento de la máquina. Funcionan mediante pequeños pasos controlados, lo que permite regular el desplazamiento de cada eje.

Los mecanismos de transmisión conectan los motores con las partes móviles de la estructura y transforman su movimiento giratorio en movimiento lineal.

## 3. Diseño mecánico

La estructura de esta CNC utiliza una arquitectura modular basada en perfilería de aluminio y piezas auxiliares.

El diseño modular permite organizar los componentes por secciones y facilita el montaje y mantenimiento de la máquina.

Los tres ejes trabajan de manera coordinada para permitir el desplazamiento del sistema dentro del área de trabajo.

## 4. Hardware y conexiones

El sistema electrónico está compuesto por los siguientes elementos:

Arduino UNO: funciona como controlador principal.

CNC Shield: permite conectar los motores y sus controladores.

Drivers A4988: controlan el funcionamiento de los motores a pasos.

Fuente de alimentación: proporciona la energía necesaria para el sistema de motores.

Estos componentes trabajan en conjunto para recibir las instrucciones y convertirlas en movimientos físicos.

## 5. Software

Para controlar la máquina se utilizan dos programas principales:

GRBL 1.1: firmware que interpreta las instrucciones de movimiento y controla los motores.

OpenBuilds CONTROL: funciona como interfaz para conectar la computadora con la CNC, enviar comandos y ejecutar archivos G-code.

La comunicación con la máquina se realiza mediante una conexión USB al Arduino.

## 6. Calibración

La calibración es importante para conseguir que los movimientos de la máquina correspondan con las distancias indicadas en las instrucciones.

En esta etapa se revisan los movimientos de los ejes y se ajustan los parámetros necesarios para mejorar la precisión.

## 7. Primer archivo G-code

El G-code es un lenguaje de instrucciones utilizado para indicar a la máquina qué movimientos debe realizar.

Los archivos con extensión .nc contienen instrucciones que permiten controlar los desplazamientos y ejecutar una trayectoria determinada.

Antes de ejecutar un archivo es importante revisar que las instrucciones sean compatibles con la máquina y que el área de trabajo esté libre.

## 8. Flujo de trabajo con FabModules

FabModules permite convertir diseños digitales en instrucciones que pueden utilizarse en máquinas de fabricación digital.

El flujo general consiste en partir de un diseño, preparar sus trayectorias y generar el archivo correspondiente para la máquina.

De esta manera, el diseño digital se transforma en instrucciones que la CNC puede interpretar y ejecutar.

## 9. Proceso de armado

Estas fotografías muestran distintas etapas del montaje de la CNC Plotter: el ensamble de la estructura, la colocación de piezas y soportes, y la integración de los motores y conexiones electrónicas.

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

## 10. Prueba de funcionamiento con G-code

En el siguiente video se observa la máquina funcionando mientras ejecuta las instrucciones del código. Esta prueba permite ver cómo el sistema de control convierte los comandos enviados a la CNC en movimiento de sus ejes.

<video controls playsinline preload="metadata" width="100%" class="project-video">
  <source src="{{ '/proyectovideo.mp4' | relative_url }}" type="video/mp4">
  Tu navegador no puede reproducir este video.
</video>

## Avance actual

La CNC ya cuenta con el montaje documentado y una prueba de funcionamiento en la que ejecuta instrucciones mediante G-code. Quedan por registrar, si se realizan, los ajustes de calibración, las pruebas de precisión y los resultados de dibujo sobre el área de trabajo.
