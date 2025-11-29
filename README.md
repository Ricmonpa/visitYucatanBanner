# Yucatán Banner Campaign - DV360/CM360

Banners interactivos para campaña de Yucatán en Google Marketing Platform.

## Estructura

- `300x600/` - Banners formato 300x600px
- `300x250/` - Banners formato 300x250px
- `728x90/` - Banners formato 728x90px

## Versión A: Infraestructura (300x600)

Banner principal con slideshow automático incluyendo:
- Video de fondo
- Múltiples imágenes con texto animado
- ClickTag dinámico para DV360/CM360

### Deploy en Vercel

Para deployar el banner específico en Vercel, configura:
- **Root Directory:** `300x600/Ver_A_Infraestructura`
- **Framework Preset:** Other (Static HTML)
- **Build Command:** (dejar vacío)
- **Output Directory:** (dejar vacío)

### ClickTag

El banner soporta clickTag dinámico vía parámetro URL:
```
?clickTag=%%CLICK_URL_UNESC%%
```

Fallback: `https://visityucatan.com/about#contact-form`

