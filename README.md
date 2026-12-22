# Planificador de Viajes en Coche · Visor 3D

Repositorio con el visor 3D de la ruta Villaviciosa de Odón → Cabo de Palos.

## Dominio personalizado

El sitio está configurado para:

**https://travel.andelmanager.es**

### Pasos para activarlo

1. **GitHub Pages**
   - Ve a **Settings → Pages**
   - Source: Deploy from a branch → `main` / root
   - Custom domain: `travel.andelmanager.es` (debería aparecer automáticamente por el archivo CNAME)
   - Marca **Enforce HTTPS** cuando esté disponible

2. **DNS en tu proveedor del dominio (Andelmanager.es)**
   Crea este registro:

   | Tipo  | Nombre / Host | Valor                          | TTL  |
   |-------|---------------|--------------------------------|------|
   | CNAME | travel        | managerdlpulpo.github.io       | 3600 |

   (En algunos paneles se escribe `travel.andelmanager.es` o solo `travel`)

3. Espera la propagación DNS (puede tardar de unos minutos a unas horas).

Una vez activo, el visor 3D estará disponible en **https://travel.andelmanager.es**.

## Contenido

- `index.html` → Visor 3D completo (terreno, edificios, vegetación, ruta)
- `CNAME` → Dominio personalizado
- `requirements.txt` → Para la versión Streamlit (opcional)

Datos de peajes basados en tarifas 2026 de R-4 y AP-36.
