# Tienda SENA · Proyecto Final con Docker Compose

Aplicación web de catálogo de productos desplegada con Docker Compose. Incluye frontend en React + Vite servido con Nginx, API REST en Node.js + Express, base de datos MySQL 8.4 con volumen persistente y healthcheck, y cliente web Adminer para administración de la base de datos.

## Requisitos
- Docker y Docker Compose (v2 o superior)

## Cómo desplegar
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/Fernando1658/tienda-sena-docker-compose.git
   cd tienda-sena-docker-compose
   ```
2. Copiar `.env.example` a `.env` y completar los valores:
   ```bash
   cp .env.example .env
   ```
3. Ejecutar todos los servicios:
   ```bash
   docker compose up -d --build
   ```
4. Abrir en el navegador:
   - Tienda (Frontend): `http://localhost:8080`
   - API Health: `http://localhost:3000/api/health`
   - Adminer: `http://localhost:8081` (Servidor: `db`, Usuario: `root`, BD: `tienda`)

## Servicios y puertos
| Servicio | Imagen / Build | Puerto | Descripción |
|---|---|---|---|
| `frontend` | `./frontend` (`fernanado577/web-tienda:3.0`) | `8080:80` | Interfaz web React servida con Nginx Alpine |
| `backend` | `./backend` (`fernanado577/api-tienda:3.0`) | `3000:3000` | API REST Node.js 20 + Express conectada a MySQL |
| `db` | `mysql:8.4` | Interno `3306` | Base de datos persistente con volumen `datos` |
| `adminer` | `adminer` | `8081:8080` | Cliente web para consultar la base de datos |

## Flujo de ramas (Gitflow)
- `dev`: rama de desarrollo donde se integran cambios, pruebas y evidencias.
- `QA`: rama de validación previa antes de pasar a producción.
- `main`: rama estable con versiones probadas mediante Pull Request desde `QA`.

## Entregables en el repositorio
- `evidencias/`: taller documentado completo en Word (`taller_docker_kevin_martinez.docx`) y PDF (`taller_docker_kevin_martinez.pdf`).
- `video/`: demostración sincronizada del proyecto (`ProyectoFinal_Martinez_Kevin.mp4`).

## Imágenes en Docker Hub
- https://hub.docker.com/r/fernanado577/api-tienda
- https://hub.docker.com/r/fernanado577/web-tienda

## Autor
Kevin Fernando Martínez Pérez · Ficha 3407799 (Curso Docker · Ficha 3663942)
