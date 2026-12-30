# NO SLOP! (NESLOP!)

*(“Neslop!” is Slovak for “Lay off the booze!” If your AI gives a bartender six fingers on one hand, it’s had one too many.)*

**An AI design skill for posters, invitations and price lists.** Start with a brief or a photo of a design you want to improve. The skill looks for a detail customers would recognize even if you covered up the name of the business.

**[Download NO SLOP! 2.4.1][zip]** · [Install](#install) · [Try it](#try-it) · [Read the skill](no-slop/SKILL.md) · [Slovak edition][sk]

![Before and after a Christmas market menu redesign. The original shows bottles on wooden signs. The redesign lines up the prices beside a glass of ice that turns into snowy mountains.](docs/no-slop.webp)

*The same three drinks, the same prices, the original Slovak headline. On the right, the ice in the glass becomes a mountain range. Look closely and you’ll spot a skier and a cable car.*

## Install

If your app supports skill imports, upload **[no-slop-2.4.1.zip][zip]**. Choose this file under **Assets** on the [release page][release]. The automatically generated source archives contain the whole repository.

For Codex, run this command in your project with the [Skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add milanrybovic/no-slop --skill no-slop --agent codex
```

For a manual install, extract the ZIP and copy the entire [`no-slop` folder](no-slop) into your app’s skills directory. Keep `SKILL.md` and `agents/openai.yaml` together.

**Upgrading from an earlier version?** Install `no-slop` and use `$no-slop` in new prompts. Existing installations still respond to `$neslop`.

## Try it

### Redesign a menu from a photo

Attach the original, then ask for the change that matters most.

> Use $no-slop to redesign this menu so people can read the prices while waiting in line. Keep every item, serving size and price exactly as shown. Ask me about anything hidden by glare.

### Design a new poster

Give the skill a detail that sets the event apart.

> Use $no-slop to design an A3 poster for an evening greenhouse tour. Every visitor gets a flashlight at the door. Show me three ideas for the front window.

One concept might fill the page with a gardener’s plant label. Another might shine a flashlight through the veins of a leaf. A third might form a crescent moon in the gap between two leaves.

### Refine one design

> Use $no-slop to turn the second concept into a 4:5 post. Keep the beam of light and make the date easier to read on a phone. Leave the other two designs alone.

### Get a critique first

> Use $no-slop to review this poster without changing it. What can someone read from across the street? Give me the three most important fixes in order.

## What to expect

- **A short brief.** The skill checks what you supplied and asks up to three questions about the setting, the content and the visual direction. Say “no questions” to skip this step. Missing facts get flagged.
- **Distinct concepts.** By default, you get three approaches and a recommendation based on where the design will appear. Ask for one if you want a single option.
- **A check against the original.** For a redesign, the skill asks which images to keep and checks names, prices, dates and labels against the source. Review the final copy before printing.
- **Separate language choices.** You can discuss a design in English and keep the artwork in Slovak or another language.

The result depends on the tools available in your app. With image and layout tools, the skill can generate artwork and typeset the copy separately. In a text-only chat, it provides a layout plan, the exact copy and an image prompt for each concept.

## Original Slovak edition

The [Slovak 2.2.0 package][sk] and its [illustrated setup guide for ChatGPT and Claude][guide] remain available. The original Slovak edition uses the command `$neslop`.

Created by [Milan Rybovič][guide].

[zip]: https://github.com/milanrybovic/no-slop/releases/download/v2.4.1/no-slop-2.4.1.zip
[release]: https://github.com/milanrybovic/no-slop/releases/tag/v2.4.1
[sk]: https://github.com/milanrybovic/no-slop/releases/download/v2.2.0/neslop-2.2.0.zip
[guide]: https://milanrybovic.sk/neslop/
