# Idea compartible

[![Idea compartible](guia/assets/banner-es.jpg)](https://inematds.github.io/ideia-compartilhavel/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Un método gratuito para quien tiene un producto o un pequeño negocio y quiere que el cliente saque el móvil y les muestre a sus amigos cómo recibe el producto. Le describes tu negocio a una IA creativa (una IA conversacional, como Claude o ChatGPT) y recibes tres trucos para la entrega, cada uno con una escena de 10 segundos, su coste y una prueba con 10 clientes. No hace falta programar. Solo tienes que copiar y completar una instrucción. No hay promesas de que se haga viral. La prueba te muestra si la escena funciona con tus clientes.

## 📖 Guía de uso

Guía completa (página de presentación y paso a paso): **https://inematds.github.io/ideia-compartilhavel/guia/es/**

## La instrucción para pegar en tu IA

Cambia solo lo que está entre corchetes:

```
Eres un estratega creativo de producto. Voy a describirte un negocio y quiero una propuesta de innovación que haga que los clientes quieran grabar y compartir.

Negocio y producto: [qué vendes, en 2 líneas]
Cliente típico y ocasión de compra: [quién compra y cuándo]
Precio y margen aproximados: [importe]
Restricciones: [presupuesto para el truco, normativa sanitaria, espacio, equipo]
Dónde comparte contenido el cliente habitualmente: [Instagram, TikTok, WhatsApp...]

Usa este método: producto común sin modificar + un truco en la entrega que se convierta en una escena de revelación + escena vertical de hasta 10 s + un motivo claro para que el cliente grabe + alcance sin anuncios.

Entrega 3 ideas. Para cada una:
1. El truco, en una frase.
2. La escena de revelación, plano a plano, en 10 s.
3. Por qué alguien ajeno al negocio volvería a publicar el vídeo.
4. Coste del truco por unidad y cómo probarlo con 10 clientes en una semana.
5. La métrica de la prueba: cuántos vídeos publicaron los clientes por iniciativa propia.
6. Riesgos: derechos de autor, seguridad, higiene y expectativas.
7. Texto y etiqueta que el cliente podría usar al publicar el vídeo.

Reglas: no prometas que se hará viral ni inventes cifras de alcance. Si la idea ya existe en el mercado, dilo. Prioriza la que cueste menos probar.
```

## Contenido

- [`metodo.md`](metodo.md): los 5 elementos, la prueba de 5 preguntas, los límites y la instrucción principal.
- [`exemplos/`](exemplos/): `01-torta-princesa.md` (análisis de un caso que circula en redes), `02-oficina.md` y `03-livraria.md` (negocios ficticios cuyas ideas generó GPT 6.3 Astra con la suscripción de Codex a partir de la instrucción principal. Los costes son estimaciones del modelo).
- [`guia/`](guia/): la página de la guía en portugués, inglés y español.

---

## Instalación técnica

El método está escrito en texto y no requiere ningún programa ni dependencia. Para usarlo, basta con una IA conversacional (desde la web, la aplicación, Claude Code o Codex). La guía es HTML estático en `guia/` (PT), `guia/en/` y `guia/es/`. GitHub Pages la publica desde la raíz de la rama `main` mediante el flujo de trabajo de `.github/workflows/pages.yml`.

En este proyecto, el modelo creativo se usa exclusivamente mediante suscripción (Claude Code o Codex). Cada archivo de `exemplos/` indica qué modelo lo escribió.

## El proceso, de principio a fin

1. 🧠 **Caso de partida**: en el ejemplo 1 se analiza y resume un vídeo corto de una pastelería sobre una tarta con una muñeca princesa. Hecho.
2. 🧠 **Método**: `metodo.md` recoge los 5 elementos, la prueba de 5 preguntas y la instrucción principal. Hecho.
3. 🤖 **Ejemplos 2 y 3**: se ejecutó la instrucción principal con la suscripción de Codex (`echo "<instrucción completada>" | codex exec --skip-git-repo-check -`) para un taller y una librería ficticios. Hecho.
4. 🧠 **Guía en portugués**: `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py ideia-compartilhavel --monta`, banners y fotos con `image_gen` de Codex (`gerar-banner.sh`) y verificación con `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ideia-compartilhavel`. Hecho.
5. 🤖 **Revisión independiente**: `claude -p` con el modelo indicado en `~/.claude/runbooks/revisor-independente.md`. La evaluación se registra en `revisor-nota.py`. Hecho.
6. 🤖 **Inglés y español**: `novo-guia.py ideia-compartilhavel --idiomas` (traductor central `inema-traduz`) y banners por idioma (`gerar-banner.sh --lang en|es`). Hecho.
7. ⚙️ **Publicación**: `git push` a `main`. GitHub Pages publica automáticamente mediante el flujo de trabajo. Hecho (15/12/2026).
8. 🤖 **Vídeos de demostración**: uno por ejemplo, con `/explicavideo` en inemaccbot. Se añadirán a la sección de vídeos de la guía (en los 3 idiomas) y a este README. Pendiente.
9. 🧠 **Portal y redes**: ficha en inema.club (`atualiza-portal`) y publicación en Telegram INEMA.VIBE e Instagram/TikTok, después de los vídeos. Pendiente.

Tres perspectivas del proyecto: hoja de ruta (este README, la guía y `metodo.md`) · manual de implementación (la instrucción principal contiene todos los pasos y no hay una implementación técnica que reproducir) · kit (este repositorio).