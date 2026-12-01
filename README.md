# XenonBytes — Frontend

Interfaz web de la tienda **XenonBytes**: catálogo de productos con paginación, filtros y búsqueda, carrito de compras por usuario, autenticación, un catalogador de productos y un asistente de chat con IA.

## Stack

- **React 19** + **TypeScript**
- **Vite 8** — bundler y servidor de desarrollo con HMR.
- **React Router 7** — enrutado del lado del cliente.
- **TanStack Query (React Query) 5** — manejo de estado del servidor, caché y sincronización.
- **Tailwind CSS 4** (vía `@tailwindcss/vite`) — estilos.
- **Oxlint** — linter.

## Estructura del proyecto

El código se organiza por **features** (cada dominio agrupa sus componentes, hooks, servicios y tipos):

```
FRONTEND/
├── public/                    # Recursos estáticos (favicon, icons)
├── src/
│   ├── main.tsx               # Entry point: BrowserRouter + QueryClient + AuthProvider
│   ├── App.tsx                # Definición de rutas
│   ├── index.css              # Estilos globales (Tailwind)
│   ├── features/
│   │   ├── auth/              # Login, registro, perfil, contexto y rutas protegidas
│   │   ├── cart/              # Mini carrito, hooks CRUD de ítems, servicio
│   │   ├── products/          # Tarjetas de producto, paginación, servicio, pricing
│   │   ├── categoria/         # Gestión de categorías
│   │   ├── catalogador/       # Formulario de catalogación de productos (IA)
│   │   └── chat/              # Asistente de chat (IA)
│   ├── routers/               # Layout y routers por sección (Productos, Carrito)
│   ├── hooks/                 # Hooks genéricos (ej. useDebounce)
│   ├── types/                 # Tipos TypeScript compartidos
│   └── assets/                # Imágenes
├── .env.development           # VITE_API_URL para desarrollo
├── .env.production            # VITE_API_URL para producción
├── vercel.json                # Rewrites para SPA en Vercel
├── vite.config.ts
└── package.json
```

## Rutas de la aplicación

| Ruta           | Componente        | Acceso |
|----------------|-------------------|--------|
| `/`            | `LoginForm`       | Público |
| `/registro`    | `RegisterForm`    | Público |
| `/productos`   | `ProductosRouter` | Protegido |
| `/carrito`     | `CarritoRouter`   | Protegido |
| `/perfil`      | `Perfil`          | Protegido |
| `/catalogador` | `CatalogadorForm` | Público |
| `/asistente`   | `ChatPage`        | Público |

Las rutas protegidas se envuelven con `RutaProtegida`, que redirige a `/` si no hay sesión activa.

## Requisitos previos

- **Node.js 18+**
- El **backend de XenonBytes** en ejecución (ver `../BACKEND/README.md`), accesible en la URL configurada en `VITE_API_URL`.

## Variables de entorno

Vite carga automáticamente el archivo según el modo:

- **Desarrollo** → `.env.development`
- **Producción** → `.env.production`

| Variable       | Descripción | Ejemplo (dev) |
|----------------|-------------|---------------|
| `VITE_API_URL` | URL base del backend. | `http://localhost:3000` |

```env
# .env.development
VITE_API_URL=http://localhost:3000
```

> Las variables deben empezar con el prefijo `VITE_` para ser expuestas al cliente.

## Instalación y ejecución

```bash
# 1. Instalar dependencias
npm install

# 2. Arrancar el servidor de desarrollo
npm run dev
```

La app queda disponible en `http://localhost:5173` (asegúrate de que ese origen esté en `CORS_ORIGINS` del backend).

## Scripts disponibles

| Script            | Acción |
|-------------------|--------|
| `npm run dev`     | Servidor de desarrollo con HMR. |
| `npm run build`   | Compila TypeScript (`tsc -b`) y genera el build de producción con Vite. |
| `npm run preview` | Sirve localmente el build de producción. |
| `npm run lint`    | Ejecuta Oxlint sobre el código. |
| `npm run api`     | Levanta un mock de API con `json-server` sobre `db.json` (puerto 3000). |

## Build y despliegue

```bash
npm run build
```

El resultado se genera en `dist/`. El proyecto incluye `vercel.json` con *rewrites* que redirigen todas las rutas a `index.html` (necesario para una SPA con React Router). En producción se usa `VITE_API_URL` de `.env.production`.

## Datos del servidor y autenticación

- El estado del servidor se maneja con **React Query**; cada feature expone sus hooks (`useCarritoQuery`, `useCategorias`, etc.) y servicios (`fetch` a la API).
- El token JWT obtenido al iniciar sesión se gestiona desde `AuthProvider` y se envía en la cabecera `Authorization: Bearer <token>` en las peticiones protegidas.
