# CarteraPro — Gestión y Prospección de Clientes

Aplicación web desarrollada con **Next.js, React, TypeScript y Tailwind CSS** para buscar, diagnosticar y gestionar una cartera de clientes potenciales (leads) por rubro y ubicación, con visualización en mapas interactivos.

## Funcionalidades principales

- **Búsqueda y prospección por rubro y zona:** Filtrado de comercios y potenciales clientes según categoría y ubicación.
- **Mapa interactivo:** Visualización geográfica de los negocios registrados usando **Leaflet**.
- **Panel de gestión:** Seguimiento de leads, detalle individual y registro de consultas comerciales.
- **Diagnóstico web:** Evaluación básica y vista de diagnóstico por cliente (`/diagnostico/[id]`).
- **API interna:** Endpoints REST en Next.js (`/api/leads`, `/api/search`, `/api/audit`, `/api/locations`, `/api/inquiries`) con persistencia local en JSON (`data/db.json`).

## Tecnologías utilizadas

- Next.js 16 y React 19
- TypeScript
- Tailwind CSS
- Leaflet (mapas interactivos)
- Lucide React (íconos)

## Cómo ejecutarlo localmente

```bash
# Instalar dependencias
npm install

# Iniciar el servidor de desarrollo
npm run dev
```

Luego abrir [http://localhost:3000](http://localhost:3000) en el navegador.

## Contacto

Hector Uriel Taño Fernandez — [urielht46@gmail.com](mailto:urielht46@gmail.com)
