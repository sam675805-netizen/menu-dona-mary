# Menú digital — Antojitos Doña Mary (demo)

Menú digital completo para restaurante: búsqueda, categorías, carrito con
cantidades, datos del cliente y pedido armado por WhatsApp.
**Demo en vivo:** https://sam675805-netizen.github.io/menu-dona-mary/

Todos los datos (negocio, platillos, precios, teléfono) son ficticios.

## Qué incluye

- Menú con búsqueda y categorías (Antojitos, Comida corrida, Bebidas, Postres).
- Carrito completo: agregar/quitar, cantidades, subtotal por línea y total.
- Persistencia del carrito en el navegador (localStorage).
- Datos del cliente: nombre, tipo de entrega, dirección y notas.
- Resumen del pedido y envío por WhatsApp con el mensaje ya armado.
- Estados vacíos (búsqueda sin resultados, carrito vacío).
- Ilustraciones SVG propias por producto (sin fotos de stock).
- Diseño mobile-first, sin dependencias: un solo `index.html`.

## Editar

Los platillos están en el arreglo `products` dentro de `index.html`.
El número de WhatsApp está en la constante `WA`.

## Notas

- Deploy automático a Pages en cada cambio a `main`.

## Tecnología

- Un solo archivo HTML + CSS + JS, sin build.
- Publicado con **GitHub Pages** mediante **GitHub Actions**
  (`.github/workflows/pages.yml`).
- Revisión diaria automática del sitio con Actions programado
  (`.github/workflows/health-check.yml`).
