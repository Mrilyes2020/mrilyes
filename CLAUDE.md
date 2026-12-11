# CLAUDE.md

Context for any AI assistant working on this repository. Read this before changing anything.

## What this is

The personal portfolio of **ilyes badreddine rahmouni**: an applied mathematician from Bou Saada, Algeria, who builds websites, LMS platforms, Shopify stores, Telegram bots and n8n automations.

- Live site: https://mrilyes2020.github.io/mrilyes/ (GitHub Pages, served from `main`, root folder)
- Repository: https://github.com/Mrilyes2020/mrilyes
- The whole site is one file: `index.html`. No framework, no build step, no JavaScript. Keep it that way.

## The owner's situation and goal

- He has many skills and many projects, says he is scattered, and has no money to spend on tools or hosting. Everything must stay free.
- He does not market himself much. This page is his main proof of work.
- **Immediate goal:** send the link to **4 businessmen** so they see that he works a lot, ships real things, and is worth hiring or partnering with.
- A businessman gives the page about 30 seconds. So the top of the page must answer two questions right away: what can he do for my business, and what proof is there. The long skill list makes him look scattered, so it is folded away at the bottom.

## Writing rules for the page

- **No flattery, no hype.** The owner asked for this explicitly. State facts and numbers. Never use words like "passionate", "expert", "world-class", "innovative". Do not claim anything that is not true or not finished yet (for example: certificates in the LMS work belong to the "Use Ilyes" plugin, which is still in progress, so the services list does not promise them).
- Voice: lowercase, short, plain, slightly personal. English only on the page (the owner talks to the assistant in Arabic / Algerian darja).
- Style: monospace, plain-HTML look, light and dark theme through CSS variables in `:root`. Must work at phone width with no horizontal page scroll (`pre` blocks scroll on their own).

## Page structure (top to bottom)

1. Header: his photo (`me.jpg`, 320×320 crop from the same cutout used in `og.png`, shown at 104px) next to the one-line intro.
2. **what i do for businesses**: online stores, learning platforms, automation. These are 3 lines.
3. **proof**: 30+ Shopify stores plus a client referral (a client in e-commerce since 2009, 1000+ sales, referred him to a friend; no names on the page), bacplan (incubator-registered EdTech startup), athar (won Youth RISE 2026 + 1st in the Sétif regional round of the National Youth Hackathon 2026).
4. **Contact buttons**: WhatsApp (primary), Telegram, e-mail, with the raw contacts in a muted line under them.
5. About (education), things built, competitions, the upcoming vibe coding course, tools.
6. **Skills inside `<details>`**, closed by default: the a1–c2 scale explanation, then 8 categories.
7. Links elsewhere (GitHub, LinkedIn, the older Carrd portfolio), the "declaration to future me", footer.

## The skill scale

Borrowed from the CEFR language levels and applied to every skill:

| level | meaning |
|---|---|
| a1 | just started |
| a2 | knows the basics |
| b1 | can do it with effort |
| b2 | comfortable, has done real projects |
| c1 | advanced |
| c2 | expert, could teach it |

The levels are the **owner's own self-assessment**. Do not raise or lower them. When he sends a new list, his new levels replace the old ones.

The 8 categories are ai, web development, wordpress + e-commerce, design + content, marketing, math + data, security + business, and languages. The skill names were translated from his Arabic list into short English names, kept under about 28 characters so the dotted columns line up. The dot leaders are padded so the level always sits in the same column. Keep that alignment when adding skills.

## Decisions already made (do not undo)

- The skills were moved to the bottom and folded, so a busy reader sees services, proof and contact first.
- The line about watching Hunter x Hunter instead of sleeping was removed. It did not suit a business audience.
- The old "i offer some services" block was replaced by "what i do for businesses" at the top. Contact moved up as buttons.
- "vibe coding" stays at b2. It was missing from his newest list, so the old level was kept.
- His WhatsApp (+213 669 67 22 26) and Telegram (@mrilyes1) are public on purpose. He gave them to be shown.
- **athar competitions, exact facts (do not mix them up):** two different competitions. (1) **Youth RISE 2026**, organized by the Ministry of Youth, digital solutions for volunteering: team athar **won the final** on 5 Dec 2026. (2) **National Youth Hackathon 2026**: team athar won **1st place in the regional round in Sétif**, then reached the **national final in Algiers but did not win it**. Never write that they won the national hackathon.
- The book "خطة البكالوريا" was **co-written** with Gar Maârouf Boucina. Say "co-wrote", never "wrote".
- The incubator homepage and the "1st out of 18 teams" web design competition are the same project.
- "Use Ilyes" is public on GitHub (https://github.com/Mrilyes2020/plugin-use-ilyes) but still marked "in progress".
- Real client work used as proof: the Telegram game top-up bot for a phone-services shop (Flexy / BaridiMob, Python), and the client referral above.
- Open Graph and Twitter meta tags exist so that links shared in WhatsApp, Telegram and LinkedIn show a preview card. The preview image is `og.png` (1200×630, light theme, his photo cropped from a team picture, plus name, services, "30+ Shopify stores · won Youth RISE 2026" and the URL). If a fact on it changes, regenerate it.

## Deploying

Git is set up locally with `origin` pointing to `https://github.com/Mrilyes2020/mrilyes.git`. Authentication goes through Git Credential Manager. The GitHub CLI (`gh`) is **not** installed.

```
git add .
git commit -m "describe the change"
git push
```

GitHub Pages updates about a minute after the push.

## Planned next (in this order)

1. **Personal messages to the 4 businessmen.** One short message for each, saying what he can do for that specific business, with the link attached. This matters more than the page itself. It needs their names and fields from the owner.
2. **A Telegram bot that posts work updates to the site.** This should be done only after the messages are sent, because it is a new project and the owner is already scattered. The plan:
   - Add a `/ship <text>` command to his existing bot **ILYES OS**, which runs on n8n with Telegram, so no new bot is needed.
   - n8n appends `{date, text}` to an `updates.json` file in this repository through the GitHub API, using a token that stays inside n8n.
   - `index.html` gets a small "recent work" section that fetches `updates.json` and lists the latest entries with dates. It must still work if the file is missing or empty.
   - The purpose: visitors see new work being added every week. That is the proof that he works a lot.
3. **Skill proof links.** He plans a Google Drive folder with one PDF per skill showing his work (for example, the WordPress / LMS PDF shows his WordPress projects). When he sends the links, each skill name becomes a link to its PDF.
4. ~~A preview image~~ done (`og.png`).
5. **Optional custom domain** (for example `ilyes.dz` or `ilyes.me`) to replace the `/mrilyes/` URL.
