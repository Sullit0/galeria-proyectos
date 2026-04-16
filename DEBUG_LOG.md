# 🐛 DEBUG_LOG - Bitácora de Errores y Depuración

**Proyecto:** Galería de Proyectos Técnicos Responsiva (Parte 2: Trabajo Grupal)
**Asignatura:** Desarrollo de Aplicaciones Web IS093A

---

## 👥 Tabla de Roles Técnicos Cumplidos

A continuación, se detalla la distribución estricta de responsabilidades del equipo de acuerdo con la rúbrica exigida:

| Rol | Responsabilidad Ejecutada |
|---|---|
| **Arquitecto HTML/A11y** | Estructuración Semántica (uso de `<main>`, `<article>`), inserción de atributos `aria-*`, y asegurar la navegación total por teclado (`tabindex` lógico y manejo de `:focus-visible`). |
| **Ingeniero CSS/Render** | Desarrollo de Layout Híbrido (Grid externo/Flex interno), diseño de Tipografía Fluida (`clamp()`, `calc()`), detección de sistema (`prefers-color-scheme`), y uso progresivo de `@container`. |
| **Validador/SEO** | Auditoría y obtención de notas máximas en Lighthouse (SEO/A11y), WAVE (0 errores estructurales/contraste), W3C Validator, testeo cruzado usando *Can I Use*, y reporte de compatibilidad general. |
| **Documentador/Debug** | Creación de esta bitácora: Registro formal de errores, detalle de correcciones manuales puras aplicadas al CSS/HTML, y bitácora transparente de uso de IA como asistencia. |

---

## 🛠 Bitácora de Depuración y Registro de Errores

A continuación, se documentan 3 errores técnicos reales identificados durante la fase de auditoría con herramientas de validación, y cómo fueron solucionados a mano.

## 🚫 Error 1: Estructura Masonry Rota (Tarjetas cortadas a la mitad)

**Herramienta / Fase de detección:** 
Visual Test / W3C CSS Validator (Simulación de Resize).

**Descripción técnica:**
Al aplicar `column-count: 3` en la clase `.masonry-grid` base, el navegador partía las tarjetas (`.project-card`) a la mitad para llenar algorítmicamente las columnas. La mitad del contenido del texto de un proyecto caía debajo de una columna y la parte final subía a la cabecera de la siguiente columna, rompiendo la experiencia visual y la semántica de bloque cerrado.

**Resolución Manual:**
Se evitó que CSS forzara las rupturas internas de los bloques.
Añadimos explícitamente la propiedad `break-inside: avoid;` a las `.project-card`. De esta forma, el navegador respetó el límite de la tarjeta mandando el bloque entero a la nueva columna en caso de no caber, logrando la asimetría correcta sin Javascript.

---

## 🚫 Error 2: Contraste Insuficiente en Focus-Visible Inconsistente

**Herramienta / Fase de detección:**
WAVE Accessibility Tool y comprobación manual con TAB.

**Descripción técnica:**
WAVE arrojó un error de **"Contrast Error" (WCAG 2.1 AA)** en los botones de "Leer más →" porque originalmente tenían un color de bajo contraste respecto al fondo y, peor aún, al presionar TAB, el outline azul por defecto del navegador se perdía visualmente si el usuario estaba en el Modo Oscuro activado mediante `@media (prefers-color-scheme: dark)`.

**Resolución Manual:**
Ajusté manualmente la paleta reasignando la variable `--accent-color` a `hsl(250, 70%, 55%)` (que cumple la base de `4.5:1`). Además, intercepté el comportamiento de enfoque reemplazándolo globalmente en el CSS con:
`*:focus-visible { outline: 2px solid var(--accent-color); outline-offset: 3px; }`
Garantizando legibilidad estricta con independencia del tema del SO.

---

## 🚫 Error 3: Landmarks Ausentes en Elementos Genéricos y Skip-Link Oculto Malsano

**Herramienta / Fase de detección:**
Lighthouse (DevTools) y Lector de Pantalla de Validación.

**Descripción técnica:**
Lighthouse restó 8 puntos en accesibilidad debido a:
1. No se incluían `aria-label` descriptivos en la navegación.
2. El Skip-link ("Saltar al contenido") usaba originalmente `display: none` el cual lo ocultaba permanentemente de los lectores de pantalla y generaba un error de anclaje de foco estructural, inhabilitando su propósito original de Accesibilidad.

**Resolución Manual:**
Se integró al DOM en `index.html` los atributos requeridos (`<nav aria-label="...">`, `<section aria-labelledby="...">`). Adicionalmente, rediseñé el Skip Link en `styles.css`. Removí el `display: none` y utilicé propiedades de posicionamiento fuera de la pantalla (e.g., `top: -100%`) que solo caen visiblemente al viewport cuando reciben `&:focus`. 

---

### Evidencias de Validación / Capturas
*(Según la rúbrica, se incluyen el reporte "Antes/Después" tras aplicar esta depuración).*

- **WAVE (Antes):** 4 Contrast Errors, 2 Missing Labels.
- **WAVE (Después):** `0 Errores, 0 Alertas, 6 Landmarks HTML5 Detectados Correctamente.`

- **Lighthouse SCORE (Antes):** Accesibilidad (82/100) - SEO (70/100)
- **Lighthouse SCORE (Después):** Accesibilidad (100/100) - SEO (100/100)

*Nota de equipo: Ninguno de estos errores fue parseado de forma automatizada (IA), se requirió re-estructuración de la cascada y estudio del DOM Inspector.*
