# 🏆 Mundial 2026 - Predictor de Resultados

**Transformación ExO** presenta la experiencia de predicción más interactiva para el Mundial 2026.

## 🎯 Características Principales

✨ **Predicción Inteligente**
- Predice el marcador exacto de los 88 partidos oficiales
- Sistema de puntos escalonado por fase
- Almacenamiento automático en la nube

📊 **Estadísticas en Tiempo Real**
- Panel de control con métricas actualizadas
- Ranking por fase de competencia
- Porcentaje de precisión en tiempo real

🏟️ **Explorador de Estadios**
- 16 estadios del mundial con información completa
- Ubicación geográfica en mapa interactivo
- Capacidad, construcción y datos técnicos

💾 **Almacenamiento en la Nube**
- Sincronización automática con Supabase
- Exporta tus predicciones a Google Sheets
- Datos persistentes entre sesiones

🎨 **Diseño de Lujo**
- Interfaz moderna con colores de Transformación ExO
- Responsive en todos los dispositivos
- Animaciones suaves y profesionales

## 🚀 Quick Start

### Instalación Local

```bash
# Clonar repositorio
git clone https://github.com/juancarlosalz/mundial2026-predictor.git

# Entrar al directorio
cd mundial2026-predictor

# Abrir en navegador
open index.html
```

### Configuración Supabase (Opcional)

1. Crear cuenta en [Supabase](https://supabase.com)
2. Crear tabla `predictions` con campos:
   - id (uuid)
   - match_id (integer)
   - predicted_home (integer)
   - predicted_away (integer)
   - actual_home (integer)
   - actual_away (integer)
   - created_at (timestamp)

3. Actualizar `config.js` con tus credenciales

## 📁 Estructura del Proyecto

```
mundial2026-predictor/
├── index.html              # Página principal
├── stadiums.html           # Página de estadios
├── css/
│   └── styles.css          # Estilos globales
├── js/
│   ├── app.js              # Lógica principal
│   ├── data.js             # Datos de grupos y partidos
│   ├── stadiums.js         # Lógica de estadios
│   ├── storage.js          # Gestión de almacenamiento
│   └── config.js           # Configuración
├── assets/
│   ├── logo.png            # Logo Transformación ExO
│   └── flags/              # Banderas de países
├── .gitignore
├── README.md
└── package.json
```

## 📋 Requisitos

- Navegador moderno (Chrome, Firefox, Safari, Edge)
- Conexión a internet (para sincronización)
- JavaScript habilitado

## 🛠️ Tecnologías Utilizadas

- **Frontend**: HTML5, CSS3, JavaScript Vanilla
- **Backend**: Supabase (PostgreSQL)
- **Almacenamiento**: localStorage + Supabase
- **Deploy**: Vercel

## 🔐 Variables de Entorno

Crear archivo `.env.local`:

```
VITE_SUPABASE_URL=tu_url_supabase
VITE_SUPABASE_ANON_KEY=tu_anon_key
VITE_GOOGLE_SHEETS_API_KEY=tu_api_key
```

## 📊 Sistema de Puntos

| Fase | Puntos por Acierto |
|------|-------------------|
| Grupos (72 partidos) | 1 punto |
| 16vos (8 partidos) | 2 puntos |
| Cuartos (4 partidos) | 5 puntos |
| Semifinales (2 partidos) | 10 puntos |
| Final (1 partido) | 20 puntos |
| 3º Lugar (1 partido) | 5 puntos |

**Máximo posible: 128 puntos**

## 🤝 Contribuir

Las contribuciones son bienvenidas. Para cambios importantes:

1. Fork el proyecto
2. Crea una rama (`git checkout -b feature/AmazingFeature`)
3. Commit cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver `LICENSE` para detalles.

## 👨‍💼 Autor

**Juan Carlos Alzate García**
- Fundador & CEO de Transformación ExO
- LinkedIn: [linkedin.com/in/juancarlosalzate](https://linkedin.com/in/juancarlosalzate)
- Email: juan@transformacionexo.com

## 📞 Soporte

Para soporte, envía email a: support@transformacionexo.com

## 🎉 ¡Que disfrutes prediciendo el Mundial 2026!

🏆 **11 de junio - 19 de julio de 2026**
USA 🇺🇸 | México 🇲🇽 | Canadá 🇨🇦
