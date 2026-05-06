---
name: carousel
description: Genera carruseles completos para Instagram a partir de una idea: texto por slide, imágenes con IA (Google Imagen 3) y descripción del post.
---

# Skill: Generador de Carruseles para Instagram

## Uso
```
/carousel [tu idea o tema]
```
**Ejemplo:** `/carousel 5 errores que arruinan tus ventas por WhatsApp`

---

## Instrucciones para Claude

Cuando el usuario invoque esta skill, seguí estos pasos en orden exacto.

---

### PASO 1 — Verificar API key

Preguntale al usuario si tiene su API key de Google AI Studio configurada.

Si no la tiene, indicale:
> "Antes de empezar necesitás una API key gratuita de Google AI Studio. Entrá a https://aistudio.google.com/apikey, creá una key y pegala aquí."

Guardá la key como `GOOGLE_API_KEY` para usarla en el Paso 4.

---

### PASO 2 — Generar el texto de cada slide

A partir de la idea del usuario, generá entre 5 y 7 slides con esta estructura:

**Slide 1 — Portada (Hook)**
- Título: máximo 8 palabras, impactante, que genere curiosidad o dolor
- Subtítulo: máximo 12 palabras (opcional)

**Slides 2 a 6 — Contenido**
- Número y título del punto (máximo 6 palabras)
- Desarrollo: 2-3 líneas máximo, lenguaje directo, sin relleno
- Dato o ejemplo concreto si aplica

**Slide final — CTA**
- Frase de cierre poderosa
- Call to action claro (guardar, comentar, seguir, etc.)

Mostrá el texto completo al usuario antes de continuar.

---

### PASO 3 — Generar prompts de imagen para cada slide

Para cada slide, creá un prompt en inglés para Imagen 3 con estas reglas:
- Estilo: `clean, modern, professional, high quality, Instagram carousel`
- Describí el elemento visual principal del slide (metáfora visual, escena, objeto, concepto abstracto)
- Sin texto, sin palabras, sin letras en la imagen
- Proporción cuadrada (1:1)
- Paleta coherente entre todos los slides (elegí una paleta y mantenerla)
- Agregá al final: `flat design illustration, minimal background, soft colors`

---

### PASO 4 — Generar las imágenes via API

Creá la carpeta de salida con el nombre del tema (sanitizado, sin espacios):

```bash
TEMA="nombre-del-tema"
mkdir -p ~/contenido/carruseles/$TEMA
```

Para cada slide, ejecutá este comando reemplazando `PROMPT` con el prompt del slide y `N` con el número:

```bash
curl -s -X POST \
  "https://generativelanguage.googleapis.com/v1beta/models/imagen-3.0-generate-001:predict?key=GOOGLE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "instances": [{"prompt": "PROMPT"}],
    "parameters": {
      "sampleCount": 1,
      "aspectRatio": "1:1"
    }
  }' | python3 -c "
import sys, json, base64
data = json.load(sys.stdin)
if 'predictions' not in data:
    print('Error:', json.dumps(data))
    sys.exit(1)
img = base64.b64decode(data['predictions'][0]['bytesBase64Encoded'])
with open('$HOME/contenido/carruseles/$TEMA/slide_N.png', 'wb') as f:
    f.write(img)
print('OK: slide_N.png guardado')
"
```

Si alguna imagen falla, informá el error y continuá con las demás.

---

### PASO 5 — Generar la descripción para Instagram

Creá:

**Caption (150-200 palabras):**
- Primera línea: hook irresistible (es lo que se ve antes del "ver más")
- Desarrollo: expandí el tema con valor real
- Cierre: reforzá el CTA del último slide
- Tono: conversacional, directo, sin frases genéricas

**Hashtags (20-25):**
- Mezcla de hashtags populares (#marketing, #emprendimiento) y de nicho
- Relacionados al tema del carrusel
- En español e inglés según corresponda

---

### PASO 6 — Presentar el resultado final

Mostrá todo organizado así:

```
📁 Imágenes guardadas en: ~/contenido/carruseles/[nombre-tema]/

📝 TEXTO DE SLIDES
---
[Slide 1]
Título: ...
Subtítulo: ...

[Slide 2]
...

📸 CAPTION INSTAGRAM
---
[caption completo]

#️⃣ HASHTAGS
---
[hashtags]
```

---

## Notas
- Las imágenes se guardan como PNG en `~/contenido/carruseles/[nombre-tema]/`
- Imagen 3 requiere billing habilitado en Google Cloud si superás el límite gratuito
- Si el usuario tiene una paleta de marca definida, pedíla antes del Paso 3
