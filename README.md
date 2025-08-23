# 📝 Workflow: Generación y Publicación Automática de Artículos en WordPress (Blog Neurya)

## 📌 Resumen
Este workflow en **n8n** automatiza la creación y publicación de artículos en el blog de **Neurya**.  
El flujo:  
1. Genera un título con IA.  
2. Escribe un artículo completo en HTML con estilo profesional.  
3. Formatea y limpia el contenido.  
4. Genera una imagen de portada con IA.  
5. Sube la imagen a WordPress.  
6. Crea un borrador y lo publica automáticamente.  

Se ejecuta de forma programada **tres veces por semana** (lunes, miércoles y viernes a las 12:30 pm).

---

## ⏱️ Disparador
- **Nodo:** `Schedule Trigger`  
- **Descripción:** Inicia el workflow según cron `0 30 12 * * 1,3,5`.  
- **Frecuencia:** Lunes, miércoles y viernes a las 12:30 pm.  

---

## ⚙️ Flujo de Nodos

### 1. **Crear Título** (OpenAI GPT-4o)  
- Genera un título de blog (máx. 85 caracteres).  
- Temas rotan entre IA generativa, agentes autónomos, IoT, ciberseguridad, etc.  
- **Salida:** texto plano sin emojis ni comillas.  

---

### 2. **Crear Artículo** (HTTP Request → neurya.com/mwai API)  
- **Endpoint:** `/wp-json/mwai/v1/simpleTextQuery`.  
- Genera un artículo en español (300–500 palabras).  
- Estilo: **informativo, profesional**, con subtítulos y conclusión.  
- Devuelve contenido en **HTML estructurado** (h1, h2, h3, p, ul, li).  

---

### 3. **Separar contenido** (Code Node)  
- Procesa el HTML generado.  
- Extrae el `<h1>` como título.  
- Quita duplicados de encabezados.  
- Si hay subtítulo (`:` en el título), lo convierte en `<h2 class="title-sub">`.  
- Prepara campos:  
  - `title` (original)  
  - `title_safe` (sin emojis, truncado a 150 caracteres)  
  - `content_html` (HTML limpio del artículo)  

---

### 4. **Crear HTML** (OpenAI GPT-4o)  
- Re-formatea el contenido a un fragmento HTML listo para WordPress.  
- Normaliza títulos, párrafos, listas y citas.  
- Aplica estilos CSS embebidos:  
  - `.paragraph`, `.title-sub`, `.custom-list`, `.custom-quote`, `.underline`.  
- Envuelve todo en `<div class="content">…</div>`.  

---

### 5. **Generar HTML** (HTML Node)  
- Convierte el contenido generado en bloque válido de HTML para WordPress.  

---

### 6. **Crear borrador** (WordPress Node)  
- Conecta con WordPress mediante credenciales (`Wordpress Sophia`).  
- Publica un borrador con:  
  - **Título limpio (`title_safe`)**.  
  - **Contenido HTML**.  

---

### 7. **Crear imagen** (OpenAI DALL·E)  
- Genera imagen de portada a partir del título.  
- Estilo: **moderno y profesional**.  
- Formato: **1980×720 px, horizontal**.  
- Restricciones: sin texto, logotipos ni marcas de agua.  

---

### 8. **Crear Binario** (Code Node)  
- Convierte datos JSON de la imagen a binario (`binary.data`).  
- Normaliza nombre, extensión y mime type.  

---

### 9. **Subir imagen** (HTTP Request → WordPress Media API)  
- **Endpoint:** `/wp-json/wp/v2/media`.  
- Autenticación con App Password (`Sophia App Pass`).  
- Sube la imagen generada a la librería de WordPress.  

---

### 10. **Publicar** (HTTP Request → WordPress API)  
- **Endpoint:** `/wp-json/wp/v2/posts/{{ Crear borrador.id }}`.  
- Asigna la imagen subida como `featured_media`.  
- Categoría fija: **13**.  
- Estado final: **publish** (publicado).  

---

## 🔑 Configuración necesaria
- **Credenciales en n8n:**  
  - OpenAI API Key.  
  - WordPress REST API (usuario + app password).  
- **Variables usadas:**  
  - `language=Spanish`  
  - `writing_style=Informative`  
  - `writing_tone=Professional`  

---

## ✅ Ejemplo de resultado
- **Título generado:** *“Cómo la IA generativa está cambiando la educación en 2025”*  
- **Imagen:** `/wp-content/uploads/ia-educacion-2025.png`  
- **Artículo en WordPress:** publicado en categoría *Inteligencia Artificial*.  

---

## ⚠️ Limitaciones
- Dependencia de la API de OpenAI y WordPress (si fallan, no se publica).  
- La imagen generada puede no ser siempre semánticamente perfecta.  
- El contenido debe revisarse para **SEO** (no se hace optimización automática).  

---

## 🚀 Posibles mejoras
- Agregar un paso de validación SEO antes de publicar.  
- Integrar un pipeline de revisión (mandar primero a **borradores**).  
- Añadir control de temas ya usados para evitar repeticiones.  
- Guardar histórico en Google Sheets o base de datos.  
