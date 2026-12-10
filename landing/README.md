# SAFTED · Landing pública

Página pública de presentación de SAFTED. Es independiente de la aplicación (`frontend/`): no tiene sesión, se despliega aparte y usa las mismas variables de identidad visual.

## Stack

- Astro (páginas estáticas, sin JavaScript por defecto)
- Colores, radios y tipografía en `src/styles/tokens.css`, según `docs/identidad-visual.md`

## Estructura

- `src/layouts/Base.astro`: documento HTML, metadatos y hojas de estilo.
- `src/pages/index.astro`: la página principal.
- `src/styles/`: tokens y estilos globales.

## Comandos

```bash
npm install
npm run dev      # servidor de desarrollo
npm run check    # comprobación de tipos de los archivos Astro
npm run build    # build estático en dist/
npm run preview  # sirve el build
```

## Notas

- Las funciones marcadas como "En desarrollo" no deben presentarse como disponibles hasta que se completen.
- El correo de contacto (`hola@safted.example`) y el dominio de `astro.config.mjs` son de ejemplo y hay que sustituirlos.
