# NESLOP! — AI grafika bez slopu / AI graphics without the slop

**SK** · NESLOP! pomáha AI navrhnúť plagát, pozvánku alebo cenník zo zadania či fotky. Hľadá detail, podľa ktorého ľudia spoznajú tvoj podnik, aj keď zakryješ jeho názov.

**EN** · NESLOP! helps AI design a poster, invitation or price list from a brief or a photo. It looks for a detail people would recognise even if you covered up the name of the business.

**[Stiahnuť skill / Download the skill][zip]** · [Slovensky](#slovensky) · [English](#english) · [SKILL.md](neslop/SKILL.md)

![Pôvodný cenník a nový návrh s horami v pohári. A Christmas market price list before and after the redesign, with ice turning into mountains.](docs/neslop.webp)

## Slovensky

Na oboch cenníkoch sú tie isté tri nápoje za rovnaké ceny. Vpravo sa ľad v pohári mení na zasnežené hory. Ak sa pozrieš bližšie, nájdeš aj lyžiara a lanovku.

NESLOP! sa najprv krátko opýta, kde bude grafika použitá a čo má na nej zostať. Pri redizajne skontroluje údaje z predlohy. Štandardne navrhne tri rôzne riešenia, vysvetlí ich a jedno odporučí. Keď si vyberieš, ďalšie úpravy robí už len na vybranom návrhu.

### Ako začať

[Stiahni si NESLOP! 2.2.0][zip] a vyber si jeden spôsob inštalácie.

- **Import zo ZIP** · Ak aplikácia podporuje import skillov, nahraj stiahnutý ZIP. Pozri si [návod pre ChatGPT a Claude][guide].
- **Ručná inštalácia** · Rozbaľ ZIP a skopíruj celý priečinok [`neslop`](neslop) do adresára so skillmi.

### Príklady zadaní

**Redizajn z fotky** · Prilož fotku cenníka.

> Použi $neslop. Prerob tento cenník tak, aby sa dal prečítať aj z radu pred stánkom. Zachovaj názvy, objemy a ceny.

**Nový plagát** · Stačí začať nápadom.

> Použi $neslop. Navrhni plagát na večernú prehliadku skleníka. Každý návštevník dostane pri vstupe baterku. Ukáž mi tri návrhy.

Skill je napísaný po slovensky. Jazyk rozhovoru a jazyk grafiky si môžeš zvoliť samostatne. Ak chat nevie vytvárať obrázky, NESLOP! pripraví rozloženie a zadanie pre generátor.

## English

Both menus show the same three drinks at the same prices. On the right, the ice in the glass turns into snowy mountains. Look closely and you’ll spot a skier and a cable car.

NESLOP! starts with a few questions about where the design will appear and what to keep. For a redesign, it checks the details in the original. By default, it proposes three distinct designs, explains each one and recommends a favourite. Once you pick one, it applies further changes to that design alone.

### Getting started

[Download NESLOP! 2.2.0][zip] and choose one installation method.

- **ZIP import** · If your app supports importing skills, upload the ZIP file. The [illustrated guide for ChatGPT and Claude][guide] is in Slovak.
- **Manual installation** · Unzip the archive and copy the entire [`neslop`](neslop) folder into your skills directory.

### Example prompts

**Redesign from a photo** · Attach a photo of a price list.

> Use $neslop. Reply in English. Redesign this price list so people can read it while waiting in line at the stall. Keep all item names, serving sizes and prices exactly as shown.

**New poster** · Start with a detail about the event.

> Use $neslop. Reply in English and design a poster in English for an evening tour of a greenhouse. Each visitor gets a flashlight at the entrance. Show me three concepts.

The skill instructions are in Slovak. You can choose the language of the conversation and the artwork separately. If your chat can’t create images, NESLOP! provides a layout and a prompt for an image generator.

---

[Milan Rybovič][guide] · NESLOP! 2.2.0

[zip]: https://github.com/milanrybovic/neslop/releases/download/v2.2.0/neslop-2.2.0.zip
[guide]: https://milanrybovic.sk/neslop/
