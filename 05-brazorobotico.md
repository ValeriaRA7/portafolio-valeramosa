---
layout: default
title: Brazo Robótico
nav_order: 5
---

# Brazo robótico de tres grados de libertad con pinza

## 1. Objetivo y requerimientos

En esta práctica, realizada en pareja, construimos un brazo robótico capaz de tomar una pelota de **6 cm de diámetro** y mantenerla sujeta durante **5 segundos**. El proyecto integró diseño mecánico, fabricación en MDF, electrónica y programación con Arduino.

Las características principales del prototipo fueron:

| Elemento | Descripción |
|---|---|
| Estructura | Piezas de MDF de 3 mm cortadas con láser |
| Dimensiones | Aproximadamente 20 cm de altura |
| Actuadores | Cuatro servomotores: dos MG995 y dos SG90 |
| Control | Arduino y potenciómetros |
| Efector final | Pinza para sujetar la pelota |

## 2. Diseño y planos en SOLIDWORKS

Primero modelamos las piezas en SOLIDWORKS y definimos sus dimensiones para que pudieran ensamblarse. También organizamos su distribución sobre el material para aprovechar el MDF antes del corte.

<div class="gallery">
  <figure>
    <img src="/portafolio-valeramosa/assets/img/WhatsApp%20Image%202026-12-01%20at%2021.35.37%20(3).jpeg" alt="Modelo de una pieza del brazo robótico en SOLIDWORKS">
    <figcaption>Modelo de una de las piezas del mecanismo en SOLIDWORKS.</figcaption>
  </figure>
  <figure>
    <img src="/portafolio-valeramosa/assets/img/WhatsApp%20Image%202026-12-01%20at%2021.35.37%20(2).jpeg" alt="Distribución y dimensiones de las piezas del brazo robótico">
    <figcaption>Distribución y dimensiones de las piezas para su fabricación.</figcaption>
  </figure>
</div>

## 3. Fabricación y ensamble

Con los planos definidos, cortamos las piezas en MDF de 3 mm y las unimos para formar la estructura. Después instalamos los servomotores en las articulaciones y en la pinza. Durante el montaje fue importante mantener las piezas alineadas para permitir el movimiento de cada sección.

<div class="gallery">
  <figure>
    <img src="/portafolio-valeramosa/assets/img/WhatsApp%20Image%202026-12-01%20at%2021.35.37.jpeg" alt="Piezas de MDF cortadas para el brazo robótico">
    <figcaption>Piezas de MDF después del corte láser.</figcaption>
  </figure>
  <figure>
    <img src="/portafolio-valeramosa/assets/img/WhatsApp%20Image%202026-12-01%20at%2021.35.37%20(1).jpeg" alt="Primer ensamble del brazo robótico con servomotores">
    <figcaption>Ensamble de la estructura y montaje de los servomotores.</figcaption>
  </figure>
</div>

## 4. Electrónica y programación

Conectamos los servomotores al Arduino y utilizamos potenciómetros como entradas analógicas para controlar manualmente el brazo. El programa relaciona la lectura de cada potenciómetro con el ángulo de movimiento de los servomotores, permitiendo controlar las articulaciones y abrir o cerrar la pinza.

## 5. Pruebas y resultados

Durante la prueba individual conseguimos que el brazo tomara la pelota y la mantuviera sujeta durante los **5 segundos** solicitados.

En la actividad de demostración también participé con el **robot gris**. Al trabajar junto con los otros dos robots, logramos pasar la pelota de uno a otro y completar el reto colaborativo. Esta prueba permitió observar el funcionamiento del mecanismo no solo al sujetar la pelota, sino también al coordinar la entrega y recepción entre robots.

## 6. Evidencia en video

El siguiente video muestra parte de la demostración del proyecto y del trabajo realizado con los otros robots.

<video controls playsinline preload="metadata" width="100%" class="project-video">
  <source src="/portafolio-valeramosa/assets/img/videorobot.mp4" type="video/mp4">
  Tu navegador no puede reproducir este video.
</video>

## 7. Conclusión

Este proyecto permitió integrar varias etapas de un sistema mecatrónico: diseño de piezas en SOLIDWORKS, fabricación mediante corte láser, ensamble mecánico, conexión de servomotores y programación de control con Arduino. Además de cumplir el objetivo de sujetar la pelota durante el tiempo solicitado, la demostración con los otros robots añadió el reto de coordinar movimientos para transferirla entre mecanismos.
