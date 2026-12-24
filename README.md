# AI Visibility Checker: case study

People now ask AI where to eat, shop and book. This app shows a business owner if AI names them or a rival, and what to fix first.

**Try it:** [ai-visibility-demo.pages.dev](https://ai-visibility-demo.pages.dev)

![AI Visibility Checker screens turning on phones](screens/demo.webp)

> **Status: demo with sample data.** The businesses and results are invented, and no AI is asked yet. The code is private.

## The problem

An owner can look up their place on Google. They can't easily see what an AI assistant tells a customer, or why it picked someone else.

## What I built

- **A short form:** business type, country, and whether AI should look in one area, the whole country or worldwide.
- **One clear score:** how many of the five answers named you, and who was named more often.
- **The answers themselves:** each question and reply, in the languages customers use.
- **A fix list:** small jobs in order, each with how much it helps and how long it takes.
- **Place search on the phone:** 246 countries and territories, with nothing typed sent anywhere.

| The form | The score |
|---|---|
| <img src="screens/check.jpg" alt="The form" width="220"> | <img src="screens/result.jpg" alt="The score" width="220"> |

| The answers | What to fix |
|---|---|
| <img src="screens/answers.jpg" alt="The answers" width="220"> | <img src="screens/fixes.jpg" alt="What to fix" width="220"> |

## Built with

HTML, CSS and JavaScript, no framework · works offline and installs on a phone · 290 automated tests · place names from [GeoNames](https://www.geonames.org) (CC BY 4.0) · hosted on Cloudflare

---

Designed and built by [Mahfuz Tawhid](https://mahfuz-tawhid.pages.dev). Want something like this for your business? [Get in touch on LinkedIn](https://www.linkedin.com/in/mahfuz-tawhid-4633b132a/).
