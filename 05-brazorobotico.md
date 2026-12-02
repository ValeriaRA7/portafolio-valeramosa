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

<div class="gallery" style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px;margin:10px 0 18px;">
  <figure style="margin:0;text-align:center;">
    <img src="/portafolio-valeramosa/assets/img/WhatsApp%20Image%202026-12-01%20at%2021.35.37%20(3).jpeg" alt="Diseño de una pieza del brazo robótico en SOLIDWORKS" style="width:100%;max-width:240px;height:170px;object-fit:contain;border-radius:6px;">
    <figcaption style="margin-top:4px;">Modelo de una de las piezas en SOLIDWORKS.</figcaption>
  </figure>
  <figure style="margin:0;text-align:center;">
    <img src="/portafolio-valeramosa/assets/img/WhatsApp%20Image%202026-12-01%20at%2021.35.37%20(2).jpeg" alt="Distribución y medidas de las piezas sobre MDF" style="width:100%;max-width:240px;height:170px;object-fit:contain;border-radius:6px;">
    <figcaption style="margin-top:4px;">Medidas y distribución de las piezas para el corte.</figcaption>
  </figure>
</div>

## Fabricación y ensamble

Con los planos listos, cortamos las piezas en MDF de 3 mm. Después las unimos con pegamento y montamos los servomotores en la estructura. El ensamble requirió paciencia para mantener las piezas alineadas y dejar que el pegamento secara bien.

<div class="gallery" style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px;margin:10px 0 18px;">
  <figure style="margin:0;text-align:center;">
    <img src="/portafolio-valeramosa/assets/img/WhatsApp%20Image%202026-12-01%20at%2021.35.37.jpeg" alt="Piezas de MDF cortadas para fabricar el brazo robótico" style="width:100%;max-width:240px;height:170px;object-fit:contain;border-radius:6px;">
    <figcaption style="margin-top:4px;">Piezas de MDF después del corte láser.</figcaption>
  </figure>
  <figure style="margin:0;text-align:center;">
    <img src="/portafolio-valeramosa/assets/img/WhatsApp%20Image%202026-12-01%20at%2021.35.37%20(1).jpeg" alt="Primer ensamble del brazo con servomotores" style="width:100%;max-width:240px;height:170px;object-fit:contain;border-radius:6px;">
    <figcaption style="margin-top:4px;">Ensamble inicial con los servomotores.</figcaption>
  </figure>
</div>

## Programación y electrónica

Conectamos los servomotores al Arduino y usamos los potenciómetros como entradas analógicas. En el programa configuramos la relación entre el giro de cada potenciómetro y el ángulo de movimiento de las articulaciones, incluida la apertura y el cierre de la pinza.

## Pruebas y evaluación

Durante las pruebas conseguimos que el brazo agarrara la pelota y la sostuviera durante los 5 segundos requeridos, controlándolo manualmente con los potenciómetros.

En la actividad también trabajé con el robot gris. En equipo logramos pasar la pelota utilizando los otros dos robots y completar el reto.

## Video de evidencia

En el video se muestra una parte de la demostración del proyecto.

<video controls playsinline preload="metadata" style="display:block;width:100%;max-width:520px;height:auto;margin:8px 0 16px;">
  <source src="/portafolio-valeramosa/assets/img/videorobot.mp4" type="video/mp4">
  Tu navegador no puede reproducir este video.
</video>
