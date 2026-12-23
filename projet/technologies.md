<img src="../images/entetes/technologies.png" alt="Les technologies" width="100%">

# Les technologies

Ce que chaque partie de Nova utilise, et **pourquoi**. 31 outils et services, rangés par système. Clique sur un logo pour ouvrir son site.

[Le bot](#le-bot) · [La musique](#la-musique) · [L'intelligence artificielle](#lintelligence-artificielle) · [Les données](#les-données) · [Le site](#le-site) · [Les paiements et les votes](#les-paiements-et-les-votes) · [La mise en ligne et la surveillance](#la-mise-en-ligne-et-la-surveillance)

## Le bot

Le cœur : il reçoit les commandes, répond et retient les réglages.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white)](https://www.python.org) | Écrire tout Nova | Simple à lire, et très riche pour Discord comme pour l'IA |
| [![discord.py](https://img.shields.io/badge/discord.py-5865f2?style=flat-square&logo=discord&logoColor=white)](https://discordpy.readthedocs.io) | Parler avec Discord | La bibliothèque la plus connue pour faire un bot en Python, et elle gère aussi le vocal |
| [![aiohttp](https://img.shields.io/badge/aiohttp-2c5bb4?style=flat-square&logo=aiohttp&logoColor=white)](https://docs.aiohttp.org) | Faire tourner le site et appeler les autres services | Il traite plein de demandes en même temps, dans le même programme que le bot |
| [![Pillow](https://img.shields.io/badge/Pillow-c24fd0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3Qgd2lkdGg9IjE4IiBoZWlnaHQ9IjE4IiB4PSIzIiB5PSIzIiByeD0iMiIgcnk9IjIiLz4gPGNpcmNsZSBjeD0iOSIgY3k9IjkiIHI9IjIiLz4gPHBhdGggZD0ibTIxIDE1LTMuMDg2LTMuMDg2YTIgMiAwIDAgMC0yLjgyOCAwTDYgMjEiLz48L3N2Zz4%3D)](https://python-pillow.org) | Dessiner les images | Cartes de bienvenue et grilles d'avatars, fabriquées à la demande |

## La musique

[![Nova Lavalink](https://img.shields.io/badge/Nova_Lavalink-0e0f13?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iNCIgeT0iNCIgd2lkdGg9IjE2IiBoZWlnaHQ9IjE2IiByeD0iNCIgZmlsbD0id2hpdGUiLz48L3N2Zz4%3D)](https://status-lavalink.ezagroup.org)

Le son est préparé en dehors de Nova, pour qu'il reste fluide.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![Lavalink](https://img.shields.io/badge/Lavalink-ff7139?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTkgMThWNWwxMi0ydjEzIi8%2BIDxjaXJjbGUgY3g9IjYiIGN5PSIxOCIgcj0iMyIvPiA8Y2lyY2xlIGN4PSIxOCIgY3k9IjE2IiByPSIzIi8%2BPC9zdmc%2B)](https://lavalink.dev) | Préparer et envoyer le son | Fait seulement pour ça. Nova en a trois, qui se remplacent |
| [![Wavelink](https://img.shields.io/badge/Wavelink-22a9bd?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEwIDEzYTUgNSAwIDAgMCA3LjU0LjU0bDMtM2E1IDUgMCAwIDAtNy4wNy03LjA3bC0xLjcyIDEuNzEiLz4gPHBhdGggZD0iTTE0IDExYTUgNSAwIDAgMC03LjU0LS41NGwtMyAzYTUgNSAwIDAgMCA3LjA3IDcuMDdsMS43MS0xLjcxIi8%2BPC9zdmc%2B)](https://wavelink.dev) | Relier Nova à Lavalink | Il gère les lecteurs, les files et les filtres audio |
| [![DAVE](https://img.shields.io/badge/DAVE-5865f2?style=flat-square&logo=discord&logoColor=white)](https://daveprotocol.com) | Chiffrer le vocal | Le chiffrement de bout en bout de Discord, que Nova sait utiliser |
| [![Spotify](https://img.shields.io/badge/Spotify-1aa34a?style=flat-square&logo=spotify&logoColor=white)](https://developer.spotify.com) | Lire le titre et l'artiste d'un lien | Spotify ne laisse pas les bots diffuser sa musique : seules les informations servent |
| [![LRCLIB](https://img.shields.io/badge/LRCLIB-7c5cf0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0ibTExIDcuNjAxLTUuOTk0IDguMTlhMSAxIDAgMCAwIC4xIDEuMjk4bC44MTcuODE4YTEgMSAwIDAgMCAxLjMxNC4wODdMMTUuMDkgMTIiLz4gPHBhdGggZD0iTTE2LjUgMjEuMTc0QzE1LjUgMjAuNSAxNC4zNzIgMjAgMTMgMjBjLTIuMDU4IDAtMy45MjggMi4zNTYtNiAyLTIuMDcyLS4zNTYtMi43NzUtMy4zNjktMS41LTQuNSIvPiA8Y2lyY2xlIGN4PSIxNiIgY3k9IjciIHI9IjUiLz48L3N2Zz4%3D)](https://lrclib.net) | Trouver les paroles | Elles arrivent avec l'heure de chaque ligne, donc elles suivent la chanson |
| [![Radio Browser](https://img.shields.io/badge/Radio_Browser-3f7fe0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTQuOSAxNi4xQzEgMTIuMiAxIDUuOCA0LjkgMS45Ii8%2BIDxwYXRoIGQ9Ik03LjggNC43YTYuMTQgNi4xNCAwIDAgMC0uOCA3LjUiLz4gPGNpcmNsZSBjeD0iMTIiIGN5PSI5IiByPSIyIi8%2BIDxwYXRoIGQ9Ik0xNi4yIDQuOGMyIDIgMi4yNiA1LjExLjggNy40NyIvPiA8cGF0aCBkPSJNMTkuMSAxLjlhOS45NiA5Ljk2IDAgMCAxIDAgMTQuMSIvPiA8cGF0aCBkPSJNOS41IDE4aDUiLz4gPHBhdGggZD0ibTggMjIgNC0xMSA0IDExIi8%2BPC9zdmc%2B)](https://www.radio-browser.info) | Chercher une radio | Un annuaire libre, avec plus de 50 000 radios du monde entier |
| [![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)](https://ffmpeg.org) | Lire les radios et la voix de Nova | La référence pour lire presque tous les formats de son |

## L'intelligence artificielle

Plusieurs services, pour ne jamais dépendre d'un seul.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![Google Gemini](https://img.shields.io/badge/Google_Gemini-8e75f0?style=flat-square&logo=googlegemini&logoColor=white)](https://ai.google.dev) | Répondre, agir, lire les images, modérer | Rapide, à l'aise en français, et capable d'utiliser des outils |
| [![Groq](https://img.shields.io/badge/Groq-e0533a?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTQgMTRhMSAxIDAgMCAxLS43OC0xLjYzbDkuOS0xMC4yYS41LjUgMCAwIDEgLjg2LjQ2bC0xLjkyIDYuMDJBMSAxIDAgMCAwIDEzIDEwaDdhMSAxIDAgMCAxIC43OCAxLjYzbC05LjkgMTAuMmEuNS41IDAgMCAxLS44Ni0uNDZsMS45Mi02LjAyQTEgMSAwIDAgMCAxMSAxNHoiLz48L3N2Zz4%3D)](https://groq.com) | Transcrire la voix, et remplacer Gemini s'il est surchargé | Très rapide : en vocal, chaque seconde d'attente se sent |
| [![Voix Microsoft](https://img.shields.io/badge/Voix_Microsoft-0067b8?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTguOCAyMHYtNC4xbDEuOS4yYTIuMyAyLjMgMCAwIDAgMi4xNjQtMi4xVjguM0E1LjM3IDUuMzcgMCAwIDAgMiA4LjI1YzAgMi44LjY1NiAzLjA1NCAxIDQuNTVhNS43NyA1Ljc3IDAgMCAxIC4wMjkgMi43NThMMiAyMCIvPiA8cGF0aCBkPSJNMTkuOCAxNy44YTcuNSA3LjUgMCAwIDAgLjAwMy0xMC42MDMiLz4gPHBhdGggZD0iTTE3IDE1YTMuNSAzLjUgMCAwIDAtLjAyNS00Ljk3NSIvPjwvc3ZnPg%3D%3D)](https://learn.microsoft.com/azure/ai-services/speech-service/) | Donner sa voix à Nova | Des voix françaises naturelles |
| [![Google Traduction](https://img.shields.io/badge/Google_Traduction-4285f4?style=flat-square&logo=googletranslate&logoColor=white)](https://translate.google.com) | Voix de secours | Elle prend la suite si celle de Microsoft ne répond pas |
| [![AssemblyAI](https://img.shields.io/badge/AssemblyAI-4b57d6?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEyIDJhMyAzIDAgMCAwLTMgM3Y3YTMgMyAwIDAgMCA2IDBWNWEzIDMgMCAwIDAtMy0zWiIvPiA8cGF0aCBkPSJNMTkgMTB2MmE3IDcgMCAwIDEtMTQgMHYtMiIvPiA8bGluZSB4MT0iMTIiIHgyPSIxMiIgeTE9IjE5IiB5Mj0iMjIiLz48L3N2Zz4%3D)](https://www.assemblyai.com) | Transcription de secours | Elle prend la suite si Groq ne répond pas |

## Les données

Ce qui doit survivre à un redémarrage.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org) | Garder réglages, coins, playlists et tickets | Très solide : un changement est enregistré en entier, ou pas du tout |
| [![Neon](https://img.shields.io/badge/Neon-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0ibTYgMTQgMS41LTIuOUEyIDIgMCAwIDEgOS4yNCAxMEgyMGEyIDIgMCAwIDEgMS45NCAyLjVsLTEuNTQgNmEyIDIgMCAwIDEtMS45NSAxLjVINGEyIDIgMCAwIDEtMi0yVjVhMiAyIDAgMCAxIDItMmgzLjlhMiAyIDAgMCAxIDEuNjkuOWwuODEgMS4yYTIgMiAwIDAgMCAxLjY3LjlIMThhMiAyIDAgMCAxIDIgMnYyIi8%2BPC9zdmc%2B)](https://neon.tech) | Héberger cette base | Elle est séparée de Nova : redémarrer Nova n'y touche pas |

## Le site

Affiché par Nova elle-même, sans site à part, derrière Cloudflare.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![HTML](https://img.shields.io/badge/HTML-e34f26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/HTML) | La structure des pages | Fabriquées par Nova, avec les vraies données du moment |
| [![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/CSS) | L'apparence | Écrite à la main, avec un thème clair et un thème sombre |
| [![JavaScript](https://img.shields.io/badge/JavaScript-b59b00?style=flat-square&logo=javascript&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/JavaScript) | Les parties qui bougent | Le strict nécessaire, pour que les pages restent légères |
| [![GSAP](https://img.shields.io/badge/GSAP-0a8a3a?style=flat-square&logo=greensock&logoColor=white)](https://gsap.com) | Les animations | Fluides, même sur téléphone |
| [![Lucide](https://img.shields.io/badge/Lucide-c0392b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTkuOTM3IDE1LjVBMiAyIDAgMCAwIDguNSAxNC4wNjNsLTYuMTM1LTEuNTgyYS41LjUgMCAwIDEgMC0uOTYyTDguNSA5LjkzNkEyIDIgMCAwIDAgOS45MzcgOC41bDEuNTgyLTYuMTM1YS41LjUgMCAwIDEgLjk2MyAwTDE0LjA2MyA4LjVBMiAyIDAgMCAwIDE1LjUgOS45MzdsNi4xMzUgMS41ODFhLjUuNSAwIDAgMSAwIC45NjRMMTUuNSAxNC4wNjNhMiAyIDAgMCAwLTEuNDM3IDEuNDM3bC0xLjU4MiA2LjEzNWEuNS41IDAgMCAxLS45NjMgMHoiLz48L3N2Zz4%3D)](https://lucide.dev) | Les icônes | Libres, et toutes dans le même style |
| [![Cloudflare](https://img.shields.io/badge/Cloudflare-f38020?style=flat-square&logo=cloudflare&logoColor=white)](https://www.cloudflare.com/fr-fr/) | Protéger le site | Il passe avant Nova : il filtre les robots connus, freine les attaques et refuse les connexions trop anciennes |

## Les paiements et les votes

L'argent ne passe jamais par Nova.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![Stripe](https://img.shields.io/badge/Stripe-635bff?style=flat-square&logo=stripe&logoColor=white)](https://stripe.com/fr) | Encaisser, gérer les abonnements, rembourser | Le numéro de carte va directement chez eux : Nova ne le voit jamais |
| [![top.gg](https://img.shields.io/badge/top.gg-c22b62?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0ibTkgMTIgMiAyIDQtNCIvPiA8cGF0aCBkPSJNNSA3YzAtMS4xLjktMiAyLTJoMTBhMiAyIDAgMCAxIDIgMnYxMkg1VjdaIi8%2BIDxwYXRoIGQ9Ik0yMiAxOUgyIi8%2BPC9zdmc%2B)](https://top.gg) | Voter pour Nova | L'annuaire de bots le plus connu. Le vote rapporte des coins |
| [![Discord Bot List](https://img.shields.io/badge/Discord_Bot_List-3a3d52?style=flat-square&logo=discord&logoColor=white)](https://discordbotlist.com) | Voter pour Nova | Un second annuaire : un vote de plus, donc des coins en plus |

## La mise en ligne et la surveillance

Pour avancer vite sans rien casser.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![GitHub](https://img.shields.io/badge/GitHub-24292f?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTE1IDIydi00YTQuOCA0LjggMCAwIDAtMS0zLjVjMyAwIDYtMiA2LTUuNS4wOC0xLjI1LS4yNy0yLjQ4LTEtMy41LjI4LTEuMTUuMjgtMi4zNSAwLTMuNSAwIDAtMSAwLTMgMS41LTIuNjQtLjUtNS4zNi0uNS04IDBDNiAyIDUgMiA1IDJjLS4zIDEuMTUtLjMgMi4zNSAwIDMuNUE1LjQwMyA1LjQwMyAwIDAgMCA0IDljMCAzLjUgMyA1LjUgNiA1LjUtLjM5LjQ5LS42OCAxLjA1LS44NSAxLjY1LS4xNy42LS4yMiAxLjIzLS4xNSAxLjg1djQiLz48cGF0aCBkPSJNOSAxOGMtNC41MSAyLTUtMi03LTIiLz48L3N2Zz4%3D)](https://github.com) | Garder chaque version du projet | On peut voir chaque changement, et revenir en arrière |
| [![Render](https://img.shields.io/badge/Render-3a3d52?style=flat-square&logo=render&logoColor=white)](https://render.com) | Héberger Nova | La nouvelle version démarre à côté de l'ancienne, donc presque sans coupure |
| [![pytest](https://img.shields.io/badge/pytest-0a7ea4?style=flat-square&logo=pytest&logoColor=white)](https://docs.pytest.org) | Vérifier Nova avant chaque mise en ligne | Plus de 900 vérifications en une minute |
| [![Better Stack](https://img.shields.io/badge/Better_Stack-4f46b8?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTcgMTh2LTZhNSA1IDAgMSAxIDEwIDB2NiIvPiA8cGF0aCBkPSJNNSAyMWExIDEgMCAwIDAgMSAxaDEyYTEgMSAwIDAgMCAxLTF2LTFhMiAyIDAgMCAwLTItMkg3YTIgMiAwIDAgMC0yIDJ6Ii8%2BIDxwYXRoIGQ9Ik0yMSAxMmgxIi8%2BIDxwYXRoIGQ9Ik0xOC41IDQuNSAxOCA1Ii8%2BIDxwYXRoIGQ9Ik0yIDEyaDEiLz4gPHBhdGggZD0iTTEyIDJ2MSIvPiA8cGF0aCBkPSJtNC45MjkgNC45MjkuNzA3LjcwNyIvPiA8cGF0aCBkPSJNMTIgMTJ2NiIvPjwvc3ZnPg%3D%3D)](https://betterstack.com) | Surveiller de l'extérieur | Il prévient l'équipe, même si Nova ne répond plus du tout |

## Comment on choisit

1. **Il fait une seule chose, et bien.** La musique, c'est Lavalink. L'argent, c'est Stripe.
2. **Il a un remplaçant** quand c'est important : [trois serveurs de musique](../coulisses/serveurs-lavalink.md), une IA de secours, une voix de secours. Si le premier traîne, Nova passe au suivant sans attendre qu'il tombe : [les mesures](../audits/vitesse-2026-12/README.md).
3. **Il reçoit le moins de données possible.** Ce que chaque service reçoit est écrit dans la [politique de confidentialité](https://nova.ezagroup.fr/confidentialite).

> [!NOTE]
> Les numéros de version exacts ne sont pas publiés, pour ne pas aider quelqu'un qui chercherait une faille. Les logos appartiennent à leurs propriétaires, et leur présence ne veut pas dire que ces entreprises sont partenaires de Nova.

---

<div align="center">

[← L'arborescence](arborescence.md) · [Tout le dossier](README.md) · [Des mises à jour en continu →](mises-a-jour.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
