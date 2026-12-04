# Hoja de proyecto – Airetec

Formulario de **Hoja de proyecto** de Airetec: datos del proyecto, equipos, SSO, horario de trabajo, permisos y facturación. Se llena en el navegador y se guarda como PDF tamaño Carta. El PDF lleva los datos dentro y se puede volver a abrir con **Cargar PDF**.

## Abrir

- **Computadora:** abre el enlace de la página en Chrome o Edge.
- **Celular (plan B):** abre el enlace y agrégala a la pantalla de inicio:
  - **Android (Chrome):** menú ⋮ → *Instalar aplicación* o *Agregar a la pantalla principal*.
  - **iPhone (Safari):** Compartir → *Agregar a inicio*.

Después de abrirla una vez, funciona sin internet.

## Privacidad

Los datos que se escriben en la hoja **no se envían a ningún servidor**. Se quedan en el navegador del aparato (borrador e Info vendedor) y en el PDF que guarda cada vendedor.

## Archivos

| Archivo | Para qué |
| --- | --- |
| `index.html` | La hoja (incluye el manual en el botón **Info**). |
| `manifest.webmanifest` | Nombre, ícono y colores para instalarla como app. |
| `sw.js` | Permite usarla sin internet. |
| `iconos/` | Íconos de la app. |

## Publicar una versión nueva

1. Sube el nuevo `index.html` (reemplaza el anterior).
2. En `sw.js`, cambia `VERSION` (por ejemplo `hoja-v1` → `hoja-v2`).
3. Los celulares toman la versión nueva la siguiente vez que abran la app con internet.

Coordinación de Información · Airetec, S.A.
