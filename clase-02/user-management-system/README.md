# User Management System

Sistema de gestión de usuarios. Proyecto integrador del programa de Desarrollo Web Full Stack.

## Estado actual

| Clase | Contenido |
|-------|-----------|
| 01 | Estructura HTML5: inicio, registro, confirmación y contacto |
| 02 | CSS3: design tokens, Flexbox, Grid y diseño responsive (Mobile First) |

## Estructura

```
user-management-system/
├── frontend/
│   ├── css/
│   │   └── styles.css
│   ├── index.html
│   ├── register.html
│   ├── success.html
│   └── contact.html
└── README.md
```

## Cómo verlo

Abrir `frontend/index.html` en el navegador (o usar la extensión Live Server de VS Code).

## Decisiones de diseño

- CSS externo único, reutilizado por todas las páginas.
- Variables CSS en `:root` como sistema de diseño (colores, radio, espaciado).
- `box-sizing: border-box` global.
- Mobile First: estilos base para pantallas chicas y `@media (min-width)` para 768px y 1024px.
- Sin frameworks (sin Bootstrap ni Tailwind) ni JavaScript por ahora.

> Los formularios usan GET hacia `success.html` sólo para simular la navegación. No crean usuarios ni deben recibir datos reales.
