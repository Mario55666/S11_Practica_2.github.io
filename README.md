# Análisis Visual Interactivo — CRT2

**📚 Semana 11 · Semiótica de la Imagen · 2026**

Este repositorio contiene el código fuente de una aplicación web interactiva diseñada para la asignatura de **Semiótica de la Imagen** (Docente: Mg. Mario Quiroz). La plataforma permite a los estudiantes realizar un análisis profundo del discurso visual en afiches cinematográficos, aplicando conceptos clave de la semiótica.

---

## 🎯 Objetivo de la Actividad

La herramienta facilita la identificación y deconstrucción de mensajes visuales a través de cuatro dimensiones de análisis:
1. **Código Visual:** Sistemas de signos predominantes (composición, paleta cromática, tipografía, etc.).
2. **Denotación:** Descripción literal y objetiva de los elementos en la imagen.
3. **Connotación:** Valores, mitos, estereotipos o emociones sugeridas (mito naturalizado).
4. **Falacia Referencial:** La forma en que la representación se confunde con la realidad o anestesia la percepción crítica.

---

## ✨ Características Principales

* **Interfaz de Pantalla Dividida (Dual-Screen):** * **Pantalla 1 (Izquierda):** Muestra un ejemplo resuelto de forma estática (afiche de *Mission: Impossible – Fallout*) con hotspots interactivos y una matriz de análisis completa como guía.
  * **Pantalla 2 (Derecha):** Área de trabajo del estudiante.
* **Galería de Selección:** Un selector visual con múltiples afiches de películas (Star Wars, Ant-Man, Sicario, etc.) y enlaces directos a sus respectivos tráilers en YouTube.
* **Constructor de Hotspots Interactivos:** Permite a los estudiantes hacer clic sobre la imagen seleccionada para colocar pines (marcadores) categorizados por dimensión semiótica, añadiendo etiquetas, títulos y descripciones.
* **Matriz de Análisis Dinámica:** Campos de texto expansibles para redactar el análisis detallado de las cuatro dimensiones.
* **Formulario de Envío:** Recopilación de datos del equipo (nombres, correo, sección) para la entrega final del trabajo.

---

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructura semántica del documento y contenedores interactivos.
* **CSS3:** * Uso de CSS Variables (Custom Properties) para la paleta de colores (`--ink`, `--paper`, `--accent`, etc.).
  * CSS Grid y Flexbox para diseños responsivos.
  * Animaciones y transiciones suaves (`@keyframes hsPulse`).
  * Fuentes de Google Fonts: *Playfair Display*, *DM Sans*, y *DM Mono*.
* **JavaScript (Vanilla):** Lógica para la colocación de hotspots, tooltips globales (`#g-tip`), selección de imágenes y manejo del formulario (script incluido en la estructura).

---

## 🚀 Instrucciones de Uso (Para el Estudiante)

1. **Revisa el Ejemplo:** Observa el panel izquierdo para entender cómo se aplica cada dimensión semiótica usando los "Hotspots" (H1, H2, H3, H4) y leyendo la matriz de ejemplo.
2. **Selecciona tu Pieza:** En el panel derecho, elige uno de los afiches disponibles en la galería. Puedes hacer clic en el ícono "▶" para ver el tráiler de la película y obtener más contexto.
3. **Coloca los Hotspots:** * Selecciona una dimensión semiótica en el Constructor (Código, Denotación, Connotación o Falacia).
   * Llena los campos solicitados (Etiqueta, Elemento, Título, Descripción).
   * Haz clic en **"+ Agregar hotspot"** o directamente sobre la imagen para posicionarlo.
4. **Completa la Matriz:** Redacta el análisis completo en los cuatro cuadros de texto inferiores basándote en los marcadores que has colocado.
5. **Envía el Trabajo:** Ingresa los nombres de los integrantes de tu equipo, correo institucional y sección, y presiona el botón de enviar.

---

## 📂 Estructura del Proyecto

El proyecto está autocontenido en un solo archivo que incluye:
* `<!DOCTYPE html>`: Definición del documento.
* `<style>`: Todo el diseño, sistema de grillas y UI/UX de la aplicación.
* `<body>`: Elementos estructurales divididos en `.screen-left` (ejemplo) y `.screen-right` (ejercicio).
* `<script>`: Control de tooltips, coordenadas de clics, interacción de botones y manejo del DOM.