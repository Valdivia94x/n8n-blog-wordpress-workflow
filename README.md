📝 Workflow: Generación y Publicación de Artículos en WordPress con IA
📌 Resumen

Este workflow en n8n automatiza la creación de artículos para un blog y su publicación en WordPress.
El flujo:

Genera un título y contenido con un modelo de IA.

Crea una imagen destacada mediante un generador de imágenes IA.

Publica el artículo (texto + imagen) en WordPress.

📸 Diagrama / Captura

(Agrega aquí una captura de tu workflow en n8n o un diagrama sencillo con flechas).

⚙️ Descripción de los nodos

Trigger (Schedule)

Corre todos los días a las 10:00 AM.

Nodo IA (OpenAI / LLM)

Genera título y contenido del artículo.

Prompt usado: “Escribe un artículo corto (500 palabras) sobre tendencias en IA y automatización, tono profesional pero accesible”.

Nodo Imagen (Image Generation / DALL·E / Stable Diffusion)

Genera imagen destacada para el artículo.

Estilo: minimalista, profesional, 16:9.

Nodo WordPress (HTTP Request / WordPress Node)

Publica el artículo con título, cuerpo y URL de la imagen.

Categoría: Inteligencia Artificial.

Estado: Publicado.

🔑 Configuración requerida

Credenciales en n8n:

API Key de OpenAI (para texto e imagen).

Usuario + contraseña o token de aplicación para WordPress.

Variables de entorno (.env):

OPENAI_API_KEY=xxxxx
WORDPRESS_URL=https://tublog.com
WORDPRESS_USER=admin
WORDPRESS_PASSWORD=xxxxx

🛠️ Cómo ejecutar

Importa el archivo JSON del workflow en tu instancia de n8n.

Configura las credenciales en n8n → Credentials.

Ajusta el horario en el Schedule Node si deseas otra frecuencia.

Ejecuta manualmente la primera vez para validar.

✅ Ejemplo de salida

Título generado: “5 formas en que la IA está transformando el marketing digital en 2025”

Imagen generada: /uploads/ia-marketing-2025.png

Artículo publicado en WordPress: Ver post

⚠️ Limitaciones

El contenido puede requerir revisión manual (estilo, ortografía).

La imagen generada puede no siempre ser adecuada.

Requiere conexión estable al endpoint de WordPress.

🚀 Posibles mejoras

Añadir verificación para no publicar temas repetidos.

Integrar con Google Sheets para llevar control de artículos publicados.

Agregar un paso de moderación (ej: mandar a borradores en lugar de publicar directo).