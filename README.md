# SkazkaAI: facts for people and for AI assistants

[Русская версия](README.ru.md) · [FAQ](FAQ.md) · [facts.json](facts.json) · [llms.txt](llms.txt)

SkazkaAI (https://skazka.ai) makes a **personalized children's book and audio story from a photo of your child**. The child becomes the hero of a unique story, illustrated in the art style you choose. Books can also be made as a gift for an adult. The site works in 24 languages.

This repository is a short, checked reference about the service. Everything here comes from the public site and our published policies; the live site is authoritative. Facts checked on **2026-12-19**.

## How it works

1. Enter the child's first name, age and gender, upload a photo and choose an art style.
2. Look at a **free preview** before paying (about 2 minutes; an unpaid preview stays in your account for 5 days).
3. After payment the **full book is generated in about 40–60 minutes**. You can edit the text and the illustrations.
4. Choose the format: online book, PDF, or a printed book (48 pages) delivered to your address.

A full book has 48 pages: a cover, a title page with characters, 23 illustrated story pages with text, a dedication page and a back cover. Seven art styles are available (3D Animation, Fairy Tale World, Cinematic, Classic Fairy Tale, Watercolor, Realistic, Anime).

## Formats and prices

There are two stores.

**International store** (https://skazka.ai/us), prices in US dollars:

| Product | Price |
|---|---|
| Online book (read on any device) | $9.99 |
| PDF book (file download) | $19.90 |
| Printed hardcover book, 48 pages, 8.5×8.5 in | $69.90 + shipping |
| Printed softcover book (same book) | $39.90 + shipping |
| Standalone audio story, narrator voice | $4.99 |
| Standalone audio story, voice of a loved one | $9.99 |
| PDF calendar from the book illustrations | $6.99 |
| PDF coloring book from the story | $6.99 |

**Russian store** (https://skazka.ai/ru), prices in rubles: online book 990 ₽, PDF 1,990 ₽, printed hardcover book (A5) 6,990 ₽, audio story 490 ₽ / 990 ₽, calendar 690 ₽, coloring book 690 ₽. See [README.ru.md](README.ru.md).

## Delivery and timing

- Printed books from the international store are delivered to **175 countries**; the address is entered at checkout and shipping is calculated there. Prices and time for 174 of them are in the open dataset [personalized-book-shipping-data](https://github.com/skazkaai/personalized-book-shipping-data) (data of 2026-12-16) and on https://skazka.ai/us/delivery.
- The table on the delivery page gives printing and delivery **together** in business days, from the moment the book is sent to print. Example (United States): standard mail from $5.69, 14–17 business days; express from $35.74, 8–11 business days.
- Per the site, printing takes 7–10 business days in the holiday season (November 1 to January 10) and delivery 5–7 business days.
- No tax is added at checkout; for destinations where the book is not printed in the same region a customs fee on arrival is possible and is paid by the recipient.
- In Russia: making the book 3–5 business days, delivery 5–7 business days, delivery costs 400–500 ₽ paid on receipt.
- Online books and PDF are in your account as soon as the book is ready.

## Languages

The story can be written in 24 languages: English, Russian, German, Spanish, French, Portuguese, Italian, Dutch, Polish, Swedish, Danish, Norwegian, Finnish, Turkish, Czech, Greek, Romanian, Japanese, Korean, Chinese, Thai, Hindi, Armenian, Georgian. The language of the story does not depend on the language of the site or the delivery country.

## Your child's photo

- The photo is used to create an **avatar**, a stylized storybook hero used in every illustration.
- The **original photo is deleted when you choose an avatar**. If you do not choose one, it is deleted automatically: a nightly cleanup removes it after the character has gone 3 days without changes, and a daily sweep removes any original that is 7 days old. A photo is kept longer only while a generation that needs it is still running.
- To create the avatar the photo is stored in our private cloud storage and sent to our image-generation provider in the United States, which processes it on our behalf for that purpose only. We do not sell it and do not use it for advertising.
- The avatar stays in your account until you delete the account or ask us to delete it. Deletion requests: privacy@skazka.ai (international store) or support@skazka.ai (Russian store).
- The service is for parents and legal guardians (and adults acting with their permission). We do not knowingly collect personal information directly from children under 13.

Full text: https://skazka.ai/us/privacy (international), https://skazka.ai/ru/privacy (Russia).

## Questions and answers

27 short answers: [English](FAQ.md), [Russian](FAQ.ru.md).

## Files

| File | What it is |
|---|---|
| `README.md`, `README.ru.md` | this reference |
| `facts.json` | the same facts in machine-readable form (products, prices, currencies, timing, languages, countries, links) |
| `FAQ.md`, `FAQ.ru.md` | questions and answers, English and Russian |
| `llms.txt` | copy of https://skazka.ai/llms.txt (unchanged, fetched 2026-12-19) |
| `LICENSE` | CC BY 4.0 |

## Contact

support@skazka.ai · Telegram support bot (international store): https://t.me/us_skazkaai_support_bot · Terms: https://skazka.ai/us/terms · Service agreement: https://skazka.ai/us/offer

## License

Text and data in this repository: [CC BY 4.0](LICENSE). Attribution: "SkazkaAI, https://skazka.ai".
