# 📝 PROMPT FRONTEND

## 🎯 Sobre el Proyecto

**TaskManager** es una aplicación web moderna para gestión de tareas personales, desarrollada con **React + Vite**. Esta SPA (Single Page Application) permite a los usuarios crear, editar, eliminar y organizar sus tareas de manera intuitiva, con un sistema de autenticación robusto.

---

## ✨ Características Principales

- 🔐 **Autenticación completa** - Registro, login y logout seguro
- 📋 **Gestión de tareas** - CRUD completo de tareas personales
- 🎨 **Interfaz moderna** - Diseño responsivo y user-friendly
- 🛡️ **Rutas protegidas** - Navegación segura basada en autenticación
- 📱 **Responsive design** - Perfecta en móviles y desktop
- ⚡ **Rápida carga** - Optimizada con Vite

---

## 🏗️ Arquitectura del Proyecto

```
src/
├── components/
│   ├── Footer.jsx              # Pie de página
│   ├── Header.jsx              # Navegación principal
│   ├── PrivateRoute.jsx        # Protección de rutas privadas
│   ├── PublicRoute.jsx         # Rutas públicas
│   ├── TaskInput.jsx           # Formulario para crear tareas
│   ├── TaskItem.jsx            # Componente individual de tarea
│   └── TaskList.jsx            # Lista de tareas
├── context/
│   └── AuthContext.jsx         # Estado global de autenticación
├── hooks/
│   └── useTasks.jsx            # Hook personalizado para tareas
├── layout/
│   └── Layout.jsx              # Layout principal de la app
├── pages/
│   ├── Login.jsx               # Página de inicio de sesión
│   ├── MisTareas.jsx           # Dashboard principal
│   ├── NotFound.jsx            # Página 404
│   └── Register.jsx            # Página de registro
├── router/
│   └── RouterApp.jsx           # Configuración de rutas
├── services/
│   ├── apiAuth.js              # Servicios de autenticación
│   └── apiTasks.js             # Servicios de tareas
├── styles/
│   └── index.jsx               # Estilos globales
└── utils/
    └── formatDate.js           # Utilidades para fechas
```

---

## 🛠️ Stack Tecnológico

| Tecnología | Propósito |
|-----------|-----------|
| **React 18** | Librería principal de UI |
| **Vite** | Build tool y dev server |
| **React Router DOM** | Enrutamiento SPA |
| **Context API** | Gestión de estado global |
| **CSS Modules** | Estilos modulares |
| **JavaScript ES6+** | Lenguaje principal |

---

## 🚀 Instalación y Configuración

### Prerrequisitos
- Node.js 16+ 
- npm o yarn

### Pasos de instalación

1. **Clona el repositorio**
   ```bash
   git clone https://github.com/dexnou/front-prompt.git
   cd frontend-prompt-master
   ```

2. **Instala las dependencias**
   ```bash
   npm install
   ```

3. **Configura las variables de entorno**
   ```bash
   cp .env.example .env
   ```

4. **Inicia el servidor de desarrollo**
   ```bash
   npm run dev
   ```

---

## � Scripts Disponibles

```bash
npm run dev      # Servidor de desarrollo (modo hot-reload)
npm run build    # Build de producción
npm run preview  # Preview del build local
npm run lint     # Análisis de código con ESLint
```

---

## 🎨 Flujo de la Aplicación

### 1. Autenticación
- **Registro**: Los nuevos usuarios crean una cuenta
- **Login**: Autenticación con JWT tokens
- **Protección**: Rutas automáticamente protegidas

### 2. Gestión de Tareas
- **Crear**: Agregar nuevas tareas con título y descripción
- **Listar**: Ver todas las tareas del usuario autenticado
- **Editar**: Modificar tareas existentes
- **Eliminar**: Borrar tareas no deseadas
- **Estado**: Marcar tareas como completadas

### 3. Navegación
- **Header dinámico**: Cambia según el estado de autenticación
- **Rutas protegidas**: Redirección automática al login
- **Footer consistente**: Información del desarrollador

---

## 🔧 Configuración del Entorno

### Variables de entorno (.env)
```env
VITE_API_URL=http://localhost:3000/api
VITE_APP_NAME=TaskManager
```

### Configuración de Vite (vite.config.js)
```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    open: true
  }
})
```

---

## 🤝 Contribución

¿Quieres contribuir? ¡Genial! Sigue estos pasos:

1. Fork el proyecto
2. Crea una rama feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

---

## 👨‍💻 Desarrollado por

**Tu Nombre** - [@dexnou](https://github.com/dexnou)

---

¿Te gusta el proyecto? ¡Dale una ⭐ en GitHub!

