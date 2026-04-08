# Queries - Claude Code in Action Course

Proyecto de utilidades de consultas para una base de datos SQLite orientada a e-commerce. Desarrollado como parte del curso **Claude Code in Action**.

## Descripcion

El proyecto modela un sistema completo de comercio electronico a traves de una base de datos SQLite con tablas para clientes, productos, ordenes, inventario, promociones, reseñas y envios. Sobre ese esquema se construyen modulos de consultas en TypeScript, cada uno especializado en un dominio del negocio: desde busquedas de clientes y gestion de inventario hasta analiticas avanzadas y reportes.

Todas las funciones de consulta son asincronas (retornan `Promise`), usan queries parametrizadas para prevenir SQL injection, y estan organizadas por responsabilidad en archivos independientes dentro de `src/queries/`.

## Tecnologias

- **TypeScript** — Lenguaje principal del proyecto
- **SQLite** (sqlite3) — Base de datos embebida
- **tsx** — Ejecucion directa de TypeScript sin compilacion previa
- **Claude Agent SDK** — Integracion con el SDK de agentes de Anthropic

## Instalacion

```bash
npm run setup
```

## Estructura del Proyecto

```
queries/
├── src/
│   ├── main.ts                        # Punto de entrada de la aplicacion
│   ├── schema.ts                      # Definicion completa del esquema de la DB
│   └── queries/                       # Modulos de consultas por dominio
│       ├── customer_queries.ts        # Clientes, direcciones y segmentos
│       ├── product_queries.ts         # Catalogo de productos y categorias
│       ├── order_queries.ts           # Ordenes y detalle de items
│       ├── inventory_queries.ts       # Stock y almacenes
│       ├── promotion_queries.ts       # Promociones y descuentos
│       ├── review_queries.ts          # Reseñas de productos
│       ├── shipping_queries.ts        # Envios y seguimiento
│       └── analytics_queries.ts       # Reportes y analiticas
├── hooks/                             # Hooks de Claude Code (validacion, TSC)
├── scripts/                           # Scripts de inicializacion
├── sdk.ts                             # Ejemplo de uso del Claude Agent SDK
├── CLAUDE.md                          # Instrucciones para Claude Code
└── task.md                            # Definicion de tareas del proyecto
```
