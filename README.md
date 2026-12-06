# PymeHub — Plataforma E-Commerce Multi-vendedor

Marketplace web diseñado para digitalizar las ventas de pequeñas y medianas empresas (PYMEs) locales, centralizando múltiples tiendas y catálogos en un solo ecosistema de compra con pagos integrados.

> **Demo en vivo:** https://ayzenndev.github.io/pymehub/

## Características

- Catálogo centralizado con múltiples tiendas y productos independientes.
- Gestión de inventario y perfil propio para cada vendedor.
- Flujo de compra con carrito y checkout.
- Seguimiento de órdenes y estados de transacción por pedido.
- Autenticación de usuarios y vendedores.
- Interfaz responsive con modo claro/oscuro.

## Stack tecnológico

- **Frontend:** HTML, Tailwind CSS (CDN), JavaScript
- **Backend (proyecto):** Python · Flask · PostgreSQL
- **Pagos:** Mercado Pago API

## Estructura del proyecto

```
PYMEHUB/
├── templates/                  # Páginas del marketplace
│   ├── inicio.html             # Landing / home
│   ├── explorar.html           # Catálogo de productos
│   ├── categoria.html          # Categorías
│   ├── producto.html           # Detalle de producto
│   ├── carrito.html            # Carrito de compras
│   ├── login.html              # Inicio de sesión
│   ├── register.html           # Registro de usuario
│   ├── perfil.html             # Perfil de usuario
│   ├── dashboard.html          # Panel del vendedor
│   └── nuevo_producto.html     # Alta de producto
├── statics/
│   └── icon.jpg                # Identidad visual del proyecto
└── docs/
    └── arquitectura-backend.svg
```

## Arquitectura

La propuesta contempla una **arquitectura multi-vendedor** donde cada tienda administra de forma independiente su inventario, perfil y órdenes dentro de una misma base de datos relacional (PostgreSQL). El backend en Flask expone la lógica de negocio, la autenticación de usuarios/vendedores y el modelado de datos, mientras el checkout se integra con la **API de Mercado Pago** para procesar pagos reales y gestionar los estados de cada transacción.

![Arquitectura backend](./docs/arquitectura-backend.svg)

## Demo

Las páginas de `templates/` son un prototipo estático y se publican automáticamente en GitHub Pages mediante GitHub Actions. La página de inicio está disponible como `index.html` en el sitio publicado.

## Estado

Prototipo de interfaz (frontend). El backend (Flask + PostgreSQL + Mercado Pago) se encuentra en desarrollo.

## Créditos

Imágenes de referencia: [Unsplash](https://unsplash.com).
