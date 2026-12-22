# Planificador de Viajes en Coche · Visor 3D

Repositorio con el visor 3D de la ruta Villaviciosa de Odón → Cabo de Palos.

## Visor 3D (listo para dominio / GitHub Pages)

El archivo `index.html` contiene el visor 3D completo con:
- Terreno con elevación
- Edificios en las principales zonas
- Vegetación (árboles)
- Ruta elevada
- Marcadores de origen y destino
- Agua cerca del destino

### Activar GitHub Pages
1. Ve a **Settings → Pages**
2. Source: Deploy from a branch
3. Branch: `main` / root
4. Guarda

La URL será: `https://managerdlpulpo.github.io/planificador-viajes-3d/`

### Usar en tu propio dominio
Apunta un CNAME o subdominio a `managerdlpulpo.github.io` y configura el dominio en Settings → Pages.

## Aplicación Streamlit (cálculos de peajes, combustible, etc.)

Los archivos `app.py` y `requirements.txt` están incluidos para la versión interactiva de cálculos.

```bash
pip install -r requirements.txt
streamlit run app.py
```

Datos de peajes basados en tarifas 2026 de R-4 y AP-36.
