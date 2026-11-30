# LEADPDOC · Lámpara de escritorio automática

Lámpara de escritorio con **detección de presencia (PIR)** y **detección de oscuridad configurable (LDR + potenciómetro)**.
Proyecto integrador del curso *Dispositivos y Circuitos Electrónicos* — Tecsup Arequipa, 2026.

## Descripción
La lámpara enciende un arreglo de LEDs solo cuando detecta movimiento frente al escritorio en un ambiente oscuro.
Una perilla permite ajustar el umbral de luz para que también funcione de día. Se alimenta con 4 pilas AA (6 V).

## Características
- Sensor PIR HC-SR501: 110° de apertura, 3 m de alcance
- LDR + potenciómetro de 10 kΩ para ajustar sensibilidad
- Lógica discreta: 2× 2N2222A (Q1, Q2) + BC557A (Q3)
- Conmutación de potencia con MOSFET IRLZ44N (Q4)
- Temporizador RC (C1 = 470 µF, R11 = 100 kΩ, τ = 47 s)
- Presupuesto: S/ 30.00 (máximo permitido S/ 40.00)

## Estructura del repositorio
```
├── index.html                  # Página web del proyecto
├── estilos.css                 # Estilos de la página
├── simulacion/
│   └── LAMP.ms14               # Simulación en Multisim 14
└── docs/
    ├── entregables/            # Entregables 1 al 6 (PDF)
    └── presentacion/           # Presentación (PPTX)
```

## Ver la página web
Con GitHub Pages activado: `https://alessandrougarte.github.io/Proyecto-LEADPDOC-/#presupuesto`

En local, basta con abrir `index.html` en el navegador.

## Equipo
- Jorge Antonio Yordano Cusi Tito
- Santiago Emanuel Pérez López
- Alessandro Alberto Ugarte Marron

**Docente:** Juan Diego Cerrón Salcedo · Tecsup Arequipa, Perú · 2026
