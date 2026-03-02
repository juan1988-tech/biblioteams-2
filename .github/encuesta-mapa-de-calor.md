# Encuesta con Mapa de Calor – Biblioteams

## Herramienta seleccionada: Microsoft Clarity

Luego de evaluar distintas opciones, se seleccionó **[Microsoft Clarity](https://clarity.microsoft.com/)** como herramienta gratuita para realizar mapas de calor.

### ¿Por qué Microsoft Clarity?

| Característica | Microsoft Clarity | Optimal Workshop | Hotjar (plan gratis) |
|---|---|---|---|
| Costo | **Gratuito (sin límites)** | De pago | Limitado (35 sesiones/día) |
| Mapas de calor (clics, scroll, cursor) | ✅ | ✅ | ✅ |
| Grabación de sesiones | ✅ | ✅ | ✅ |
| Panel de análisis | ✅ | ✅ | ✅ |
| Integración con React/Vite | ✅ | — | ✅ |
| Sin límite de páginas vistas | ✅ | — | ❌ |

Microsoft Clarity es **100% gratuita**, sin límite de sesiones ni de páginas vistas, lo que la convierte en la mejor opción para este proyecto.

---

## Cómo configurar Microsoft Clarity en el proyecto

1. Crear una cuenta gratuita en https://clarity.microsoft.com/
2. Crear un nuevo proyecto y copiar el **Project ID** generado.
3. Crear el archivo `.env.local` en la raíz del proyecto copiando `.env.example`:
   ```bash
   cp .env.example .env.local
   ```
4. Reemplazar `tu_project_id_aqui` en `.env.local` con el Project ID real:
   ```
   VITE_CLARITY_PROJECT_ID=abc123xyz
   ```
   El script en `index.html` tomará este valor automáticamente al construir con Vite.
5. Desplegar la aplicación (la herramienta requiere tráfico real para generar mapas de calor).
6. En el panel de Clarity, navegar a **Heatmaps** para ver los mapas de calor por página.

---

## Diseño de la encuesta – Flujo de búsqueda de un libro

El flujo más importante del usuario es **buscar un libro en el catálogo digital**. A continuación se describen las pantallas y los elementos a evaluar con el mapa de calor.

### Flujo a evaluar

```
Landing Page
    ↓
Sección "Buscar un libro" (Hero / Sección de catálogo)
    ↓
Página del Catálogo (listado de libros)
    ↓
Detalle del libro seleccionado
```

### Preguntas que responde el mapa de calor

| # | Pregunta | Tipo de mapa |
|---|---|---|
| 1 | ¿Dónde hacen clic los usuarios al llegar a la Landing Page? | Mapa de clics |
| 2 | ¿Llegan los usuarios a la sección del catálogo haciendo scroll? | Mapa de scroll |
| 3 | ¿Usan el campo de búsqueda o navegan por el listado? | Mapa de clics |
| 4 | ¿Qué libros despiertan más interés (más clics)? | Mapa de clics |
| 5 | ¿Los usuarios llegan al botón "Pedir préstamo" en el detalle del libro? | Mapa de scroll + clics |
| 6 | ¿Hay zonas de frustración (clics en elementos no interactivos)? | Grabación de sesiones / Rage clicks |

### Métricas clave a observar

- **Click rate** en el campo de búsqueda de la Landing Page.
- **Scroll depth** en la página del catálogo.
- **Dead clicks** (clics en áreas sin acción).
- **Rage clicks** (indicador de frustración del usuario).
- **Tasa de abandono** antes de llegar al detalle del libro.

### Criterios de éxito

Los siguientes criterios se medirán durante un período de **30 días** y con un mínimo de **100 sesiones de usuario** registradas.

- ≥ 70 % de usuarios llega a la sección del catálogo desde la Landing Page.
- ≥ 50 % de usuarios interactúa con el campo de búsqueda.
- < 10 % de sesiones presenta rage clicks en el flujo de búsqueda.

---

## Recursos adicionales

- Documentación oficial de Clarity: https://docs.microsoft.com/en-us/clarity/
- Tutorial de integración React + Clarity: https://clarity.microsoft.com/blog/clarity-react/
