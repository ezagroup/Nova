<img src="../images/entetes/fonctionnement.png" alt="Comment fonctionne Nova" width="100%">

# Comment fonctionne Nova

[![Nova Lavalink](https://img.shields.io/badge/Nova_Lavalink-3a3d52?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iNCIgeT0iNCIgd2lkdGg9IjE2IiBoZWlnaHQ9IjE2IiByeD0iNCIgZmlsbD0id2hpdGUiLz48L3N2Zz4%3D)](https://status-lavalink.ezagroup.org) ![Python 3.11](https://img.shields.io/badge/Python_3.11-3776ab?style=flat-square&logo=python&logoColor=white) ![discord.py 2.7](https://img.shields.io/badge/discord.py_2.7-5865f2?style=flat-square&logo=discord&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white) ![Neon](https://img.shields.io/badge/Neon-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0ibTYgMTQgMS41LTIuOUEyIDIgMCAwIDEgOS4yNCAxMEgyMGEyIDIgMCAwIDEgMS45NCAyLjVsLTEuNTQgNmEyIDIgMCAwIDEtMS45NSAxLjVINGEyIDIgMCAwIDEtMi0yVjVhMiAyIDAgMCAxIDItMmgzLjlhMiAyIDAgMCAxIDEuNjkuOWwuODEgMS4yYTIgMiAwIDAgMCAxLjY3LjlIMThhMiAyIDAgMCAxIDIgMnYyIi8%2BPC9zdmc%2B) ![Google Gemini](https://img.shields.io/badge/Google_Gemini-8e75f0?style=flat-square&logo=googlegemini&logoColor=white) ![Groq en secours](https://img.shields.io/badge/Groq_en_secours-e0533a?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEyIDhWNEg4Ii8%2BIDxyZWN0IHdpZHRoPSIxNiIgaGVpZ2h0PSIxMiIgeD0iNCIgeT0iOCIgcng9IjIiLz4gPHBhdGggZD0iTTIgMTRoMiIvPiA8cGF0aCBkPSJNMjAgMTRoMiIvPiA8cGF0aCBkPSJNMTUgMTN2MiIvPiA8cGF0aCBkPSJNOSAxM3YyIi8%2BPC9zdmc%2B) ![Lavalink 4](https://img.shields.io/badge/Lavalink_4-ff7139?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTkgMThWNWwxMi0ydjEzIi8%2BIDxjaXJjbGUgY3g9IjYiIGN5PSIxOCIgcj0iMyIvPiA8Y2lyY2xlIGN4PSIxOCIgY3k9IjE2IiByPSIzIi8%2BPC9zdmc%2B) ![Stripe](https://img.shields.io/badge/Stripe-635bff?style=flat-square&logo=stripe&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-f38020?style=flat-square&logo=cloudflare&logoColor=white) ![Render](https://img.shields.io/badge/Render-3a3d52?style=flat-square&logo=render&logoColor=white) ![Better Stack](https://img.shields.io/badge/Better_Stack-4f46b8?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTcgMTh2LTZhNSA1IDAgMSAxIDEwIDB2NiIvPiA8cGF0aCBkPSJNNSAyMWExIDEgMCAwIDAgMSAxaDEyYTEgMSAwIDAgMCAxLTF2LTFhMiAyIDAgMCAwLTItMkg3YTIgMiAwIDAgMC0yIDJ6Ii8%2BIDxwYXRoIGQ9Ik0yMSAxMmgxIi8%2BIDxwYXRoIGQ9Ik0xOC41IDQuNSAxOCA1Ii8%2BIDxwYXRoIGQ9Ik0yIDEyaDEiLz4gPHBhdGggZD0iTTEyIDJ2MSIvPiA8cGF0aCBkPSJtNC45MjkgNC45MjkuNzA3LjcwNyIvPiA8cGF0aCBkPSJNMTIgMTJ2NiIvPjwvc3ZnPg%3D%3D) ![GitHub](https://img.shields.io/badge/GitHub-24292f?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTE1IDIydi00YTQuOCA0LjggMCAwIDAtMS0zLjVjMyAwIDYtMiA2LTUuNS4wOC0xLjI1LS4yNy0yLjQ4LTEtMy41LjI4LTEuMTUuMjgtMi4zNSAwLTMuNSAwIDAtMSAwLTMgMS41LTIuNjQtLjUtNS4zNi0uNS04IDBDNiAyIDUgMiA1IDJjLS4zIDEuMTUtLjMgMi4zNSAwIDMuNUE1LjQwMyA1LjQwMyAwIDAgMCA0IDljMCAzLjUgMyA1LjUgNiA1LjUtLjM5LjQ5LS42OCAxLjA1LS44NSAxLjY1LS4xNy42LS4yMiAxLjIzLS4xNSAxLjg1djQiLz48cGF0aCBkPSJNOSAxOGMtNC41MSAyLTUtMi03LTIiLz48L3N2Zz4%3D)

Ce qui se passe quand tu tapes une commande, expliqué simplement. Le code reste privé, mais l'idée générale est ici.

[Vue d'ensemble](#vue-densemble) · [Musique](#la-musique) · [IA](#lia) · [Voix](#lia-en-vocal) · [Sécurité](#la-sécurité) · [Mises à jour](#les-mises-à-jour) · [Vérifications](#les-vérifications) · [Données](#les-données)

## Vue d'ensemble

Le bot et le site sont **un seul programme**. C'est pour ça que le site montre en direct ce qui se passe sur Discord.

```mermaid
flowchart LR
    D([Discord]) <--> N{{"Nova<br/>bot + site"}}
    V([Le site]) <--> C["Protection<br/>Cloudflare"] <--> N
    N <--> M["Musique<br/>serveurs Lavalink"]
    N <--> I["IA<br/>Google Gemini"]
    N <--> B[("Base de données<br/>PostgreSQL")]
    N <--> S["Paiements<br/>Stripe"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class N nova
    class M,I,B,S,C part
```

| Ce qui fait tourner Nova | À quoi ça sert |
|---|---|
| **Python** et **discord.py** | Le bot |
| **Lavalink** | La musique |
| **Google Gemini**, **Groq** en secours | L'IA |
| **PostgreSQL** | Garder les réglages, les coins, les playlists |
| **Stripe** | Les paiements |
| **Cloudflare** | Protéger le site |
| **Render** | Héberger Nova |
| **Better Stack** | La surveiller de l'extérieur |

La liste complète, avec les raisons : [les technologies](../projet/technologies.md).

## La musique

Nova ne lit pas la musique elle-même. Elle la confie à **trois serveurs spécialisés**, faits seulement pour ça. Le son reste donc fluide, même quand Nova est très demandée.

```mermaid
flowchart TB
    P(["/play"]) --> R["Nova cherche<br/>le titre"]
    R --> F["File d'attente<br/>du serveur"]
    F --> L{{"Serveur<br/>de musique"}}
    L --> S(["Ton salon vocal"])
    L -.->|en panne| L2["Un des deux<br/>autres serveurs"]
    L2 -.-> S
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class L nova
    class R,F part
    class L2 ok
```

- **Un lien Spotify** : Spotify ne laisse pas les bots diffuser sa musique. Nova lit le titre et l'artiste, puis retrouve le même morceau sur une source compatible.
- **Une panne** : si le serveur de musique tombe ou ne répond plus, Nova passe la lecture sur un autre et reprend au même endroit. Elle ne revient sur le premier que quand il est de nouveau stable.
- **Un redémarrage** : Nova note régulièrement le titre, la position et la file. Quand elle revient, elle essaie de reprendre là où tu en étais.
- **L'autoplay** : quand la file est vide, Nova part du dernier titre et en cherche de proches. Elle écarte ceux déjà passés, les compilations et les versions modifiées.
- **Les paroles** : elles arrivent avec l'heure de chaque ligne. Nova les fait avancer avec la chanson, et s'arrête si tu mets en pause.
- **Personne dans le salon** : la musique s'arrête après quelques minutes, pour ne pas jouer dans le vide.

Tout le détail : [la musique](../coulisses/musique.md) et [les serveurs Lavalink](../coulisses/serveurs-lavalink.md).

## L'IA

```mermaid
flowchart TB
    Q(["@Nova"]) --> C["Droit de répondre<br/>et messages restants"]
    C --> A{{"L'IA écrit"}}
    C --> M["Modération<br/>en même temps"]
    A --> T["Outils<br/>musique, coins…"]
    T --> A
    A --> R(["La réponse"])
    M -->|message interdit| X["Rien n'est envoyé"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class A nova
    class C,M,T part
    class X stop
```

- **Elle peut agir** : mettre une musique ou donner ton solde, par exemple. Elle n'a **jamais plus de droits que toi**.
- **Pour les admins, elle prépare** : une annonce ou une cagnotte s'affiche d'abord dans une carte. Rien ne part sans un clic sur le bouton vert.
- **Elle ne bannit personne** et n'écrit à personne d'elle-même.
- **Sa mémoire est limitée** : tes derniers échanges avec elle, effacés au bout de 7 jours, et ce que tu lui demandes de retenir. Tu vois et effaces tout dans `/ia`.
- **Si l'IA principale tarde ou est surchargée**, une autre prend le relais au bout de 4 secondes. Si tout tombe, ton message ne compte pas dans ta limite du jour.

Tout le détail : [l'IA, de l'intérieur](../coulisses/ia.md).

## L'IA en vocal

```mermaid
flowchart LR
    V(["Ta voix"]) --> T["Transcrite<br/>en texte"] --> K{{"Ça s'adresse<br/>à Nova ?"}}
    K -->|oui| R["L'IA répond"] --> S(["Voix de Nova"])
    K -->|non| O["Oublié<br/>tout de suite"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class K nova
    class T,R part
    class O ok
```

Tout le détail : [la voix, de l'intérieur](../coulisses/voix.md). Aucun son n'est enregistré par Nova. En mode normal, elle ne répond qu'aux phrases qui commencent par son nom.

## La sécurité

Discord tient un journal de tout ce que font les admins et les bots. Nova le reçoit **en direct**, donc elle sait qui a fait quoi au moment où ça arrive.

```mermaid
flowchart TB
    E(["Une action<br/>sur le serveur"]) --> R{{"Normal ?"}}
    R -->|oui| O["Rien à faire"]
    R -->|non| A["La protection<br/>que tu as choisie"]
    A --> P["Alerte dans<br/>ton salon"]
    A --> C["Cahier du raid<br/>si c'est une attaque"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class R nova
    class A,P,C part
    class O ok
```

- **Rien ne s'active sans un admin.**
- **Dans le doute, Nova prévient** au lieu de punir.
- **Même un admin est surveillé** contre la destruction, car son compte peut être piraté. Seuls le propriétaire et ses personnes de confiance ne le sont pas.
- **Un bot qui bannit en masse est signalé**, même s'il est de confiance. [Comment ça marche](../securite/bots.md)

Les réglages exacts qui déclenchent une protection ne sont pas écrits ici : ça aiderait surtout ceux qui attaquent.

## Les mises à jour

Pas de V1 ni de V2 : Nova est mise à jour **en continu**, parfois plusieurs fois par jour, même pendant que tu écoutes de la musique.

1. La nouvelle version démarre **à côté** de l'ancienne, qui continue de répondre.
2. Quand elle est prête, elle prend la main.
3. L'ancienne s'en aperçoit en quelques secondes et arrête de répondre. Jamais deux réponses à la fois.
4. La musique reprend au même endroit, en **3 secondes environ**.

Les vraies mesures et le détail : [des mises à jour en continu](../projet/mises-a-jour.md).

Avant chaque mise en ligne, **plus de 900 vérifications automatiques** passent sur Nova. La version en cours est sur [nova.ezagroup.fr/version](https://nova.ezagroup.fr/version).

## Les vérifications

Nova est attaquée et chronométrée sur une copie, et les résultats sont publiés : [les audits](../audits/README.md).

## Les données

Tout le détail : [les données et les sauvegardes](../coulisses/donnees.md).

- **Tes cartes bancaires** : Nova ne les voit jamais. Le paiement se fait chez Stripe.
- **Ton mot de passe Discord** : jamais demandé. La connexion au site passe par la page officielle de Discord.
- **Ce qui est gardé**, combien de temps et pourquoi : tout est dans la [politique de confidentialité](https://nova.ezagroup.fr/confidentialite).

---

<div align="center">

[← Reconnaître la vraie équipe](arnaques.md) · [Tous les guides](README.md) · [Les coulisses →](../coulisses/README.md)

<sub><a href="https://nova.ezagroup.fr/docs/fonctionnement">La même page sur le site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
