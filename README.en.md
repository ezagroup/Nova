<div align="center">
<a href="https://nova.ezagroup.fr"><img src="images/banniere.png" alt="Nova" width="100%"></a>

[Lire en français](README.md)

**Music, AI, security, tickets and economy. One free Discord bot for your whole server.**

[Website](https://nova.ezagroup.fr) · [Add Nova](https://discord.com/oauth2/authorize?client_id=1536363240936833055&scope=bot+applications.commands&permissions=8) · [Support server](https://discord.gg/rjuRmGbFrP) · [Live status](https://nova.ezagroup.fr/status)

</div>

> [!NOTE]
> Nova speaks French. Its screens, guides and website are in French, and this page is a short introduction for everyone else.

## What is Nova?

Running a Discord server used to take five bots. Nova does the work of all of them, and everything is set up from a single card, `/config`, with buttons.

| | |
|---|---|
| **Music and radio** | YouTube and Spotify links, playlists, live lyrics, thousands of radio stations, 24/7 mode |
| **AI** | Group conversations, memory, voice chat, images. It can act for you, never with more rights than you have |
| **Security** | Nine protections against raids, spam, scams and server destruction |
| **Tickets** | An AI assistant answers first, your team takes over, transcripts are available online |
| **Economy** | Coins earned by taking part, daily missions, a shop, shared goals. Coins are never sold |
| **Community** | Welcome cards, scheduled messages, profiles, a server directory |

## Pricing

| | Free | Premium | Premium Perso |
|---|:-:|:-:|:-:|
| **For** | Everyone | A whole server | One person, on all their servers |
| **Price** | €0 | €2.99 a month or €29.99 a year | €1.99 a month |
| **AI messages, per member per day** | 20 | 150 | 150 |

Current prices are always on [the offers page](https://nova.ezagroup.fr/offres).

## No V1, no V2

Nova is updated continuously, sometimes several times a day. Every change goes through more than 800 automated checks, then goes live for every server at once. Nova may restart while you are listening. The music then picks up where it was, in about 3 seconds.

## How it works

![Python 3.11](https://img.shields.io/badge/Python_3.11-3776ab?style=flat-square&labelColor=15172a&logo=python&logoColor=white) ![discord.py 2.7](https://img.shields.io/badge/discord.py_2.7-5865f2?style=flat-square&labelColor=15172a&logo=discord&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&labelColor=15172a&logo=postgresql&logoColor=white) ![Google Gemini](https://img.shields.io/badge/Google_Gemini-8e75f0?style=flat-square&labelColor=15172a&logo=googlegemini&logoColor=white) ![Groq as backup](https://img.shields.io/badge/Groq_as_backup-e0533a?style=flat-square&labelColor=15172a&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEyIDhWNEg4Ii8%2BIDxyZWN0IHdpZHRoPSIxNiIgaGVpZ2h0PSIxMiIgeD0iNCIgeT0iOCIgcng9IjIiLz4gPHBhdGggZD0iTTIgMTRoMiIvPiA8cGF0aCBkPSJNMjAgMTRoMiIvPiA8cGF0aCBkPSJNMTUgMTN2MiIvPiA8cGF0aCBkPSJNOSAxM3YyIi8%2BPC9zdmc%2B) ![Lavalink 4](https://img.shields.io/badge/Lavalink_4-ff7139?style=flat-square&labelColor=15172a&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTkgMThWNWwxMi0ydjEzIi8%2BIDxjaXJjbGUgY3g9IjYiIGN5PSIxOCIgcj0iMyIvPiA8Y2lyY2xlIGN4PSIxOCIgY3k9IjE2IiByPSIzIi8%2BPC9zdmc%2B) ![Stripe](https://img.shields.io/badge/Stripe-635bff?style=flat-square&labelColor=15172a&logo=stripe&logoColor=white) ![Render](https://img.shields.io/badge/Render-3a3d52?style=flat-square&labelColor=15172a&logo=render&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-24292f?style=flat-square&labelColor=15172a&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTE1IDIydi00YTQuOCA0LjggMCAwIDAtMS0zLjVjMyAwIDYtMiA2LTUuNS4wOC0xLjI1LS4yNy0yLjQ4LTEtMy41LjI4LTEuMTUuMjgtMi4zNSAwLTMuNSAwIDAtMSAwLTMgMS41LTIuNjQtLjUtNS4zNi0uNS04IDBDNiAyIDUgMiA1IDJjLS4zIDEuMTUtLjMgMi4zNSAwIDMuNUE1LjQwMyA1LjQwMyAwIDAgMCA0IDljMCAzLjUgMyA1LjUgNiA1LjUtLjM5LjQ5LS42OCAxLjA1LS44NSAxLjY1LS4xNy42LS4yMiAxLjIzLS4xNSAxLjg1djQiLz48cGF0aCBkPSJNOSAxOGMtNC41MSAyLTUtMi03LTIiLz48L3N2Zz4%3D)

The bot and the website are one Python program. Music runs on dedicated Lavalink servers that can take over from each other, AI answers come from Google Gemini with Groq as a backup, data is stored in PostgreSQL, and payments are handled by Stripe.

Diagrams (in French): [behind the scenes](coulisses/README.md) · [the project](projet/README.md) · [screenshots](projet/galerie.md)

## Is it open source?

No. This repository is Nova's public showcase: guides, news and bug reports. The source code is private, and all rights belong to **EZA GROUP**. See [LICENSE.md](LICENSE.md).

<div align="center">
<a href="https://nova.ezagroup.fr"><img src="images/pied.png" alt="Nova, an EZA GROUP service, created by Harven" width="100%"></a>
</div>
