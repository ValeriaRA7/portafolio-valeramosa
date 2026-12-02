---
layout: default
title: Brazo Robótico
nav_order: 6
---
# Proyecto: Brazo robot de 3 grados de libertad y pinza

## Introducción y requerimientos

Para esta práctica en pareja, el objetivo fue diseñar y construir un brazo robótico capaz de agarrar una pelota de 6 cm de diámetro y mantenerla durante 5 segundos.

- **Actuadores:** usamos 4 servomotores: 2 MG995 para las articulaciones principales y 2 SG90 para los movimientos más ligeros y la pinza.
- **Control:** Arduino y potenciómetros para controlar manualmente los movimientos.
- **Estructura:** piezas de MDF de 3 mm cortadas con láser. El brazo mide aproximadamente 20 cm.
- **Pinza:** diseñada para abrirse y cerrarse lo suficiente para sujetar la pelota.

## Diseño y planos en SOLIDWORKS

Primero modelamos las piezas en SOLIDWORKS y definimos sus dimensiones para poder fabricarlas. También hicimos la distribución de las piezas sobre el MDF para aprovechar el material.

<div class="gallery">
  <figure>
    <img src="{{ '/assets/img/WhatsApp Image 2026-12-01 at 21.46.08.jpeg' | relative_url }}" alt="Diseño del brazo robótico en SOLIDWORKS">
    <figcaption>Diseño del proyecto y preparación de las piezas.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/WhatsApp Image 2026-12-01 at 21.46.08 (1).jpeg' | relative_url }}" alt="Piezas y estructura del brazo robótico">
    <figcaption>Detalle del proceso de fabricación y armado.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/img/WhatsApp Image 2026-12-01 at 21.46.08 (2).jpeg' | relative_url }}" alt="Brazo robótico terminado">
    <figcaption>Resultado del brazo robótico.</figcaption>
  </figure>
</div>

## Fabricación y ensamble

Con los planos listos, cortamos las piezas en MDF de 3 mm. Después las unimos con pegamento y montamos los servomotores en la estructura. El ensamble requirió paciencia para mantener las piezas alineadas y dejar que el pegamento secara bien.

## Programación y electrónica

Conectamos los servomotores al Arduino y usamos los potenciómetros como entradas analógicas. En el programa configuramos la relación entre el giro de cada potenciómetro y el ángulo de movimiento de las articulaciones, incluida la apertura y el cierre de la pinza.

## Pruebas y evaluación

Durante las pruebas conseguimos que el brazo agarrara la pelota y la sostuviera durante los 5 segundos requeridos, controlándolo manualmente con los potenciómetros.

En la actividad también trabajé con el robot gris. En equipo logramos pasar la pelota utilizando los otros dos robots y completar el reto.

## Videos de evidencia

En el video se muestra la demostración del brazo robótico y parte de las pruebas realizadas.

<div class="gallery">
  <figure>
    <video controls playsinline preload="metadata" width="100%">
      <source src="{{ '/assets/img/videorobot.mp4' | relative_url }}" type="video/mp4">
      Tu navegador no puede reproducir este video.
    </video>
    <figcaption>Demostración del brazo robótico.</figcaption>
  </figure>
</div>
