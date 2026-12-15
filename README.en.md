# Shareable Idea

[![Shareable Idea](guia/assets/banner-en.jpg)](https://inematds.github.io/ideia-compartilhavel/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

A free method for anyone with a product or a small business who wants customers to pull out their phones and show their friends how they received their purchase. Describe your business to a conversational AI like Claude or ChatGPT and get three ideas for adding a surprise to the handoff. Each idea includes a 10-second scene, a cost estimate, and a test with 10 customers. Just copy the prompt and fill in the blanks. There’s no promise of going viral. The test shows whether the scene works for your customers.

## 📖 User guide

Full guide (landing page and step-by-step instructions) **https://inematds.github.io/ideia-compartilhavel/guia/en/**

## The prompt to paste into your AI

Replace only the text inside the brackets:

```
You’re a creative product strategist. I’ll describe a business, and I want you to come up with a new idea that makes customers want to film and share their experience.

Business and product: [what you sell, in 2 lines]
Typical customer and purchase occasion: [who buys and when]
Approximate price and margin: [amount]
Constraints: [budget for the surprise, health regulations, space, staffing]
Where customers already share: [Instagram, TikTok, WhatsApp...]

Use this method: keep the everyday product as it is + add a surprise to the handoff that creates a reveal + make the scene vertical and no longer than 10 seconds + give customers a clear reason to film it + reach people without paid ads.

Give me 3 ideas. For each one:
1. Describe the surprise in one sentence.
2. Break down the 10-second reveal shot by shot.
3. Explain why someone with no connection to the business would repost it.
4. Estimate the cost of the surprise per unit and explain how to test it with 10 customers in one week.
5. Define the test metric: how many videos customers post on their own.
6. List the risks: copyright, safety, hygiene, and customer expectations.
7. Suggest a caption and hashtag a customer could use.

Rules: Don’t promise that anything will go viral or make up reach figures. If the idea already exists on the market, say so. Put the cheapest idea to test first.
```

## Contents

- [`metodo.md`](metodo.md) covers the 5 elements, the 5-question test, the method’s limits, and the master prompt.
- [`exemplos/`](exemplos/) contains `01-torta-princesa.md`, an analysis of a case circulating on social media, and `02-oficina.md` and `03-livraria.md`, two fictional businesses. GPT 6.3 Astra used the master prompt through a Codex subscription to write the ideas for the fictional businesses and estimate their costs.
- [`guia/`](guia/) contains the guide in Portuguese, English, and Spanish.

---

## Technical setup

The method is entirely text and has no software or dependencies. You can use any conversational AI through its website or app, or through Claude Code or Codex. The guide is static HTML in `guia/` (PT), `guia/en/`, and `guia/es/`. GitHub Pages serves it from the root of the `main` branch using the workflow in `.github/workflows/pages.yml`.

This project uses creative models exclusively through a Claude Code or Codex subscription. Each file in `exemplos/` identifies the model that wrote it.

## The process, from start to finish

1. 🧠 **Starting case.** Analyzed a bakery’s short princess doll cake video and summarized it in example 1. Done.
2. 🧠 **Method.** Wrote `metodo.md` with the 5 elements, the 5-question test, and the master prompt. Done.
3. 🤖 **Examples 2 and 3.** Ran the master prompt through the Codex subscription (`echo "<filled-in prompt>" | codex exec --skip-git-repo-check -`) for a fictional auto repair shop and bookstore. Done.
4. 🧠 **Portuguese guide.** Built the guide with `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py ideia-compartilhavel --monta`, generated banners and photos using Codex `image_gen` (`gerar-banner.sh`), and ran `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ideia-compartilhavel` to verify it. Done.
5. 🤖 **Independent review.** Ran `claude -p` with the template in `~/.claude/runbooks/revisor-independente.md` and recorded the score with `revisor-nota.py`. Done.
6. 🤖 **English and Spanish.** Translated the guide with `novo-guia.py ideia-compartilhavel --idiomas` (using the central translator `inema-traduz`) and generated banners for each language (`gerar-banner.sh --lang en|es`). Done.
7. ⚙️ **Publishing.** Push to `main`. GitHub Pages publishes automatically through the workflow. Done (2026-12-15).
8. 🤖 **Demo videos.** Create one video per example with `/explicavideo` in inemaccbot, then add the videos to the guide’s video section in all three languages and to this README. Pending.
9. 🧠 **Portal and social media.** Add a card to inema.club (`atualiza-portal`) and post to INEMA.VIBE on Telegram and to Instagram and TikTok once the videos are ready. Pending.

**Project resources** · Roadmap (this README, the guide, and `metodo.md`) · Playbook (the master prompt walks you through the method without any technical setup) · Kit (this repository)