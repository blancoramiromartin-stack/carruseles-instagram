# Carousel Skill para Claude Code

Skill para Claude Code que genera carruseles completos para Instagram a partir de una idea: texto por slide, imágenes con IA y descripción del post.

## ¿Qué hace?

Escribís una idea y la skill genera:
- Texto de 5-7 slides (portada, contenido y CTA)
- Imagen para cada slide usando Google Imagen 3
- Caption + hashtags listos para Instagram

## Requisitos

- [Claude Code](https://claude.ai/code) instalado
- API key gratuita de [Google AI Studio](https://aistudio.google.com/apikey)
- Python 3 (incluido en macOS y la mayoría de Linux)

## Instalación

```bash
# Crear el directorio de skills si no existe
mkdir -p ~/.claude/skills

# Descargar la skill
curl -o ~/.claude/skills/carousel.md \
  https://raw.githubusercontent.com/TU_USUARIO/carousel-skill/main/carousel.md
```

O manualmente: copiá el archivo `carousel.md` a `~/.claude/skills/carousel.md`

## Uso

Abrí Claude Code y escribí:

```
/carousel [tu idea]
```

**Ejemplos:**
```
/carousel 5 errores que cometen los dueños al responder WhatsApp
/carousel cómo duplicar tus ventas sin conseguir nuevos clientes
/carousel qué es un agente de IA y para qué sirve en tu negocio
```

La skill te va a pedir tu API key de Google AI Studio la primera vez, y luego genera todo automáticamente.

## Dónde se guardan las imágenes

Las imágenes se guardan en:
```
~/contenido/carruseles/[nombre-del-tema]/
  slide_1.png
  slide_2.png
  ...
```

## Obtener la API key de Google AI Studio

1. Entrá a [https://aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. Hacé clic en "Create API key"
3. Copiá la key y pegala cuando la skill te la pida

La capa gratuita incluye generación de imágenes hasta cierto límite mensual.

## ¿Problemas?

Si la generación de imágenes falla con error de permisos, puede que necesites habilitar billing en tu proyecto de Google Cloud. La API key gratuita de AI Studio funciona sin billing para pruebas.

---

Creado por [@blancoramiro-ai](https://youtube.com/@blancoramiro-ai)
