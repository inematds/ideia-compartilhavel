# Shareable Idea

[![Shareable Idea](guia/assets/banner-en.jpg)](https://inematds.github.io/ideia-compartilhavel/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

A free method for anyone with a product or a small business who wants customers to pull out their phones and show their friends what they got. Describe your business to a conversational AI like Claude or ChatGPT, and it will give you three tricks where the product itself transforms on camera at a moment when the customer is already filming, such as during the birthday song or when opening a gift. Each trick must meet six criteria. The transformation is visible within seconds and requires no reading, the phone is already out, someone reacts, viewers ask “How did they do that?”, the person who posts is proud to share it, and the trick is original and built into the product. Notes, messages, and jokes don’t count. All you need to do is copy the prompt and fill in the blanks. There’s no guarantee it will go viral. Testing it with 10 customers shows whether the scene works.

## 📖 User guide

The full guide, including the landing page and step-by-step instructions, is at **https://inematds.github.io/ideia-compartilhavel/guia/en/**

**🎬 Video:** [the cake customers film](https://www.youtube.com/watch?v=5qNbxyDLvPk) · [wings during the birthday song](https://www.youtube.com/watch?v=CfXKxBWrrFY) · [the box that turns into a sunflower](https://www.youtube.com/watch?v=Ul0agH65lac) (in Portuguese; AI illustrations and cost estimates, nothing was built)

## The prompt to paste into your AI

Replace only the text in brackets.

```
You’re a creative director. I want a product trick so surprising that people will film it and post it without me asking.

Business and product: [what you sell, in 2 lines]
Typical customer and purchase occasion: [who buys it, what for, and when]
Approximate price: [amount]
Constraints: [budget, health regulations, space, staff]

Example: A bakery sells a cake with a doll hidden under a cover. When you lift the cover, frosting falls around the doll like a skirt, turning her into a princess. It works because the product itself changes during the birthday song, when everyone is already filming and guests are there to react. The person who posts the video looks good for sharing it.

Every idea must pass all 6 criteria. Drop any idea that misses even one:
1. The product changes physically and visibly in 3 seconds or less. Viewers get it without sound or text. Notes, messages, labels, and jokes you have to read DO NOT count.
2. It happens when people already have their phones out, like at a party, during a gift opening, when someone arrives, or when they try something for the first time.
3. There’s a crowd or at least one person reacting, and the video captures the reaction.
4. It makes viewers ask, “How did they do that?”
5. It makes the person who posts look good for their taste, the party they threw, or the gift they picked.
6. The trick is built into the product or its packaging, and it’s original. Avoid using characters or brands that belong to someone else.

Give me 3 ideas. For each one:
1. Describe the trick in one sentence.
2. Show the scene shot by shot for a vertical video of 10 seconds or less.
3. List the 6 criteria, one per line, and explain how the idea meets each one.
4. Explain how it works, what materials it needs, and how much it costs per unit.
5. Explain how to test it with 10 customers in one week. Count how many videos they post without being asked.
6. List the risks involving safety, hygiene, rights, and what could go wrong during the reveal.

Judge the wow factor first. Drop any idea that doesn’t impress, then pick the cheapest one to test. Be honest. If an idea is just cute, say so and replace it. If it’s already on the market, say so. Don’t promise it will go viral or make up numbers about how many people it will reach.
```

## Contents

- [`metodo.md`](metodo.md) explains why the cake works, the six criteria, the wow-factor test, the method’s limits, and the master prompt.
- [`mecanismos.md`](mecanismos.md) is a catalog (in Portuguese) of 8 ways a product can transform, where each one tends to fail the six criteria, and a snippet that makes the AI test all of them on your product.
- [`exemplos/`](exemplos/) contains `01-torta-princesa.md` (an analysis of an example circulating on social media), `02-festa-infantil.md` (wings that open when the candle is blown out), and `03-presente-floricultura.md` (a black box that turns into a sunflower). The last two examples feature fictional businesses. GPT 6.3 Astra, an OpenAI model accessed through a Codex subscription, used the master prompt to write the ideas. The model estimated the costs and proposed the mechanisms.
- [`guia/`](guia/) contains the guide page in Portuguese, English, and Spanish.

## How much it costs

The guide and the kit are free. You use a creative AI with your existing monthly subscription or the free plan (not tested), with no API. Separately, you pay for the materials for the trick: in a fictional example from December 16, 2026, the AI estimated R$9.50 per gift. Get a quote in your area.

- **🧠 AI:** Reads the prompt you pasted and suggests three tricks, with the scene, estimated cost, test, and risks. Uses your plan's limit.
- **⚙️ Software, no AI:** Nothing to install. The kit is just text: you read the method, the catalog, and the examples in your browser, without using any AI.

## What’s in the kit

This kit helps you use a creative AI to find a trick that makes customers want to film your product and test the idea with 10 customers. Here’s what you get:

**The essentials**

- **[Master prompt (in Portuguese)](metodo.md)**: asks the AI for three tricks, each with a scene, an estimated cost, a test, and potential risks. You just fill in four lines about your business.
- **[The 6 criteria (in Portuguese)](metodo.md)**: shows what makes a scene grab people’s attention and tells you to drop any idea that falls short on even one criterion.
- **[Catalog of 8 mechanisms (in Portuguese)](mecanismos.md)**: lists eight ways your product can transform and shows where each mechanism can fail.
- **[Extra prompt for when you’re stuck (in Portuguese)](mecanismos.md)**: has the AI consider how each of the eight mechanisms might work with your product before suggesting ideas. Paste it at the end of the master prompt.

**What else is included**

- **[Case study: The cake with a doll that turns into a princess (in Portuguese)](exemplos/01-torta-princesa.md)**: explains, criterion by criterion, why the scene grabs people’s attention and flags risks such as using a character someone else owns the rights to.
- **[Kids’ birthday party example (in Portuguese)](exemplos/02-festa-infantil.md)**: shows the completed prompt for a fictional kids’ party venue and the AI’s three ideas, including wings that unfold when the child blows out the candle.
- **[Flower shop example (in Portuguese)](exemplos/03-presente-floricultura.md)**: shows the completed prompt for a fictional flower shop and the AI’s three ideas, including a box that turns into a giant flower.
- **[One-week test plan (in Portuguese)](exemplos/02-festa-infantil.md)**: uses the birthday party example to show the week’s schedule, a table for tracking results, and targets the AI suggests to help you decide whether the trick works.
- **[Limits and precautions (in Portuguese)](mecanismos.md)**: covers copyright, food safety, child safety, and permission to show a drawing or photo.

---

## Technical setup

The method is text and requires no software installation or dependencies. To use it, open a conversational AI on the web, in an app, through Claude Code, or through Codex. The guide consists of static HTML in `guia/` (PT), `guia/en/`, and `guia/es/`. GitHub Pages publishes it from the root of the `main` branch using the workflow in `.github/workflows/pages.yml`.

This project uses creative models exclusively through a Claude Code or Codex subscription. Each file in `exemplos/` identifies the model that wrote it.

## The process from start to finish

1. 🧠 **Starting example**. Analyzed a short bakery video featuring the princess doll cake and summarized it in Example 1. Done.
2. 🧠 **Method**. Wrote `metodo.md` with the six criteria, the wow-factor test, and the master prompt. Done (revised on December 16, 2026, because the first version accepted notes and jokes as reveals).
3. 🤖 **Examples 2 and 3**. Ran the master prompt through Codex using the subscription (`codex exec --skip-git-repo-check - < pedido-preenchido.txt`) for a fictional children’s party venue and a fictional flower shop. The completed prompt appears at the top of each example. Done (December 16, 2026, replacing the repair shop and bookstore examples because their ideas were weak).
4. 🧠 **PT guide**. The source text is in `~/projetos/output/ideia-compartilhavel-guia/corpo.pt.html`. Always edit the source when updating `guia/index.html`. Built the guide with `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py ideia-compartilhavel --monta`, generated the banners and photos with Codex `image_gen` (`gerar-banner.sh`), and checked the result with `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ideia-compartilhavel`. Done.
5. 🤖 **Independent reviewer**. Ran `claude -p` with the model specified in `~/.claude/runbooks/revisor-independente.md` and recorded the score in `revisor-nota.py`. Done.
6. 🤖 **EN and ES**. Ran `novo-guia.py ideia-compartilhavel --idiomas` using the central translator `inema-traduz`, made manual edits in `corpo.en/es.html` and saved them with `--guarda`, then generated banners for each language (`gerar-banner.sh --lang en|es`). Done.
7. ⚙️ **Publishing**. Ran `git push` on `main`. GitHub Pages publishes automatically through the workflow. Done (December 15, 2026).
8. 🤖 **Demo videos**. One per example, made with the `/explicavideo` steps, published on YouTube (lives8) through the x3 queue and linked to the guide with `python3 ~/projetos/guia-videos/guia_videos.py vincular <url> ideia-compartilhavel --tipo short`, then `rodar --repos ideia-compartilhavel`. Done (12/24/2026).
9. 🧠 **Portal and social media**. Card and videos on inema.club (`atualiza-portal`), a topic on INEMA.VIBE on Telegram (`postar-telegram`), and posts on Instagram/TikTok inema.tds (`~/projetos/metricool-inematds/publicar.sh`). Done (12/24/2026).

Project views · Roadmap (this README, the guide, and `metodo.md`) · Playbook (the master prompt provides the steps, and there’s no technical build to reproduce) · Kit (this repo).
