# 📱 Buscador de Recetas - Gourmet Go

## 🎯 Proyecto: Sprint 1 - Maquetación y Prototipo Visual

**Cliente:** Gourmet Go  
**Objetivo:** Crear un prototipo visual de alta fidelidad del "Buscador de Recetas" antes de implementar la lógica funcional.

---

## 📋 Descripción del Proyecto

Este proyecto es la **entrega del Sprint 1** del Módulo 3 del Bootcamp JavaScript. Se trata de una **página estática y completamente responsiva** que demuestra cómo se verá y se sentirá la aplicación final del Buscador de Recetas.

### Características Principales

✨ **Interfaz limpia y moderna** basada en Bootstrap 5  
📱 **Diseño completamente responsivo** (móvil, tablet, desktop)  
🎨 **Galería de recetas de ejemplo** con 6 tarjetas hard-codeadas  
🔍 **Formulario de búsqueda prominente** para búsquedas futuras  
♿ **Accesibilidad mejorada** con atributos ARIA  

---

## 📁 Estructura del Proyecto

```
EF-M3/
├── index.html                 # Estructura HTML principal
├── README.md                  # Este archivo
├── REQUIREMENTS_CHECKLIST.md  # Validación de requisitos
└── assets/
    ├── css/
    │   └── style.css          # Estilos personalizados
    ├── js/
    │   └── app.js             # JavaScript (placeholder para Sprint 2)
    └── img/                   # Carpeta para imágenes locales (futuro)
```

---

## 🚀 Cómo Usar / Visualizar

### Opción 1: Abrir en el navegador directamente

1. **Navega a la carpeta del proyecto** en el explorador de archivos
2. **Haz doble clic en `index.html`** para abrirlo en tu navegador predeterminado

### Opción 2: Usar un servidor local (Recomendado)

#### Usando **Live Server** en VS Code:
1. Abre la carpeta del proyecto en VS Code
2. Haz clic derecho en `index.html` 
3. Selecciona **"Open with Live Server"**
4. El navegador se abrirá automáticamente en `http://localhost:5500`

---

## 📦 Requisitos Técnicos

### Frameworks y Librerías Utilizadas

- **Bootstrap 5.3.0** — Framework CSS principal (CDN)
- **HTML5** — Semántica y accesibilidad
- **CSS3** — Estilos personalizados y responsive

### Navegadores Soportados

- ✅ Chrome/Edge (versiones recientes)
- ✅ Firefox (versiones recientes)
- ✅ Safari (versiones recientes)
- ✅ Dispositivos móviles iOS y Android

---

## 🎨 Responsive Design

### Puntos de Quiebre (Breakpoints)

| Dispositivo | Ancho | Columnas | Clases Bootstrap |
|---|---|---|---|
| 📱 Móvil | < 768px | 1 | `col-12` |
| 📱 Tablet | 768px - 991px | 2 | `col-md-6` |
| 🖥️ Desktop | ≥ 992px | 3 | `col-lg-4` |

**Prueba la responsividad:**
1. Abre la página en tu navegador
2. Presiona `F12` para abrir las Herramientas de Desarrollador
3. Activa el **Responsive Design Mode** (Ctrl+Shift+M en Firefox, Ctrl+Shift+I en Chrome)
4. Cambia el tamaño de la ventana para ver cómo se adapta

---

## 📋 Historias de Usuario Implementadas

### ✅ HU-01: Interfaz Principal de Búsqueda
- Encabezado claro con título "Buscador de Recetas"
- Campo de búsqueda con placeholder descriptivo
- Botón prominente usando clases Bootstrap

### ✅ HU-02: Visualización de Recetas de Ejemplo
- Galería con 6 tarjetas de recetas
- Cada tarjeta incluye:
  - Imagen (card-img-top)
  - Título (card-title)
  - Descripción breve
  - Botón "Ver receta" con clase `btn btn-primary`

### ✅ HU-03: Experiencia en Dispositivos Móviles
- Diseño 100% responsivo
- Grilla Bootstrap con clases `col-lg-4 col-md-6 col-12`
- Se adapta fluidamente de 3 columnas → 2 columnas → 1 columna

---

## 👥 Autor
**Autor:** José Luis Osses Martínez
**Proyecto:** Bootcamp JavaScript - Módulo 3  
**Cliente:** Gourmet Go  
**Fecha:** Diciembre 2025

---

## 📞 Soporte

Para preguntas o mejoras futuras, consulta los criterios de aceptación en `REQUIREMENTS_CHECKLIST.md`.
