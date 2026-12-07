# BasuraCero 🗑️🇨🇺

Plataforma web y aplicación móvil ligera (PWA) para facilitar el acceso a información sobre la recogida de basura en Cuba, conectar a las instituciones (Servicios Comunales, Poder Popular) con las personas que necesitan un servicio regular y confiable, y proteger la salud mediante alertas sanitarias.

> **Estado:** Fase de prototipado y desarrollo inicial. Proyecto académico de la Universidad de Oriente (Curso 2026–2027).

## 🎯 Problema que resuelve
Las personas no saben cuándo pasará el camión de la basura por su zona, no tienen una vía confiable para solicitar la recolección cuando el contenedor está desbordado y no saben dónde reportar un micro-vertedero. Esto genera insalubridad, estrés, pérdida de tiempo y riesgos sanitarios.

## 🚀 Tecnologías
| Capa | Tecnología |
| --- | --- |
| **Frontend** | React, Vite, TypeScript, Tailwind CSS (PWA) |
| **Backend** | Cloudflare Workers (Serverless) |
| **Base de Datos** | Supabase (PostgreSQL, Auth, Storage, Realtime) |
| **Inteligencia Artificial** | Cloudflare Workers AI, Vectorize (Embeddings, Visión artificial, PLN) |

## 📂 Estructura del proyecto
```text
BasuraCero/
├── frontend/       # Aplicación web (React + Vite + Tailwind)
├── backend/        # API y lógica de servidor (Cloudflare Workers)
├── docs/           # Documentación del proyecto (Design Thinking)
├── .env.example    # Variables de entorno de ejemplo
├── .gitignore      # Archivos ignorados por Git
└── README.md       # Este archivo
```

## ⚙️ Puesta en marcha

### Requisitos previos
- Node.js (v18 o superior)
- Cuenta en [Supabase](https://supabase.com/)
- Cuenta en [Cloudflare](https://cloudflare.com/)

### 1. Configurar variables de entorno
```bash
cp .env.example .env
# Edita el archivo .env con tus credenciales reales
```

### 2. Frontend (React + Vite)
```bash
cd frontend
npm install
npm run dev
```

### 3. Backend (Cloudflare Workers)
```bash
cd ../backend
npm install
npx wrangler dev
```

## 📚 Documentación Detallada
Para conocer el proceso completo de Design Thinking, consulta el archivo [docs/PROYECTO.md](docs/PROYECTO.md).

## 👥 Autores
- Addel Vidal García
- Miguel Ángel Banteurt Blanco
- Alejandro Colón Álvarez

*Carrera: Ingeniería Informática | Universidad de Oriente*