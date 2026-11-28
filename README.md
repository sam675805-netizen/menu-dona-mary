# Menú digital — Antojitos Doña Mary (demo)

Menú digital de restaurante con carrito y pedido directo por WhatsApp.
**Demo en vivo:** https://sam675805-netizen.github.io/menu-dona-mary/

Todos los datos (negocio, platillos, precios, teléfono) son ficticios.

## Qué incluye

- Menú por categorías con precios y cantidades.
- Carrito con total en vivo y barra fija inferior.
- Botón "Pedir por WhatsApp": arma el mensaje con el pedido completo y lo abre listo para enviar.
- Diseño pensado para celular.

## Estructura

| Archivo | Para qué |
| --- | --- |
| `index.html` | Todo el demo (HTML + CSS + JS, sin dependencias). |
| `.github/workflows/pages.yml` | Despliegue automático a GitHub Pages en cada push a `main`. |
| `.github/workflows/health-check.yml` | Tarea programada (cron diario) que verifica que el sitio responda 200. |

## Cómo adaptarlo a un cliente

1. Editar `index.html`: nombre, platillos, precios, horarios y el número de WhatsApp (constante `WA`).
2. Hacer commit a `main`: el sitio se actualiza solo en ~1 minuto gracias al workflow.

## Licencia

Demo de uso libre para mostrar a clientes.
