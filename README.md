# Queries - Claude Code in Action Course

Proyecto de utilidades de consultas para una base de datos SQLite de e-commerce. Desarrollado como parte del curso **Claude Code in Action**.

## Descripcion

Este proyecto proporciona funciones de consulta organizadas por modulos para un sistema completo de comercio electronico, incluyendo:

- Gestion de clientes y segmentos
- Catalogo de productos e inventario
- Ordenes y envios
- Promociones y reseñas
- Analiticas y reportes

## Tecnologias

- TypeScript
- SQLite (sqlite3)
- tsx (ejecucion directa de TypeScript)

## Instalacion

```bash
npm run setup
```

## Estructura del Proyecto

- `src/schema.ts` — Definicion del esquema de la base de datos
- `src/queries/` — Modulos de consultas organizados por dominio
- `src/main.ts` — Punto de entrada
