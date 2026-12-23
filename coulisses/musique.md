<img src="../images/entetes/coulisses-musique.png" alt="La musique, vue de l'intérieur" width="100%">

# La musique, vue de l'intérieur

[![Nova Lavalink](https://img.shields.io/badge/Nova_Lavalink-3a3d52?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iNCIgeT0iNCIgd2lkdGg9IjE2IiBoZWlnaHQ9IjE2IiByeD0iNCIgZmlsbD0id2hpdGUiLz48L3N2Zz4%3D)](https://status-lavalink.ezagroup.org) ![Lavalink](https://img.shields.io/badge/Lavalink-ff7139?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTkgMThWNWwxMi0ydjEzIi8%2BIDxjaXJjbGUgY3g9IjYiIGN5PSIxOCIgcj0iMyIvPiA8Y2lyY2xlIGN4PSIxOCIgY3k9IjE2IiByPSIzIi8%2BPC9zdmc%2B) ![Wavelink](https://img.shields.io/badge/Wavelink-22a9bd?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEwIDEzYTUgNSAwIDAgMCA3LjU0LjU0bDMtM2E1IDUgMCAwIDAtNy4wNy03LjA3bC0xLjcyIDEuNzEiLz4gPHBhdGggZD0iTTE0IDExYTUgNSAwIDAgMC03LjU0LS41NGwtMyAzYTUgNSAwIDAgMCA3LjA3IDcuMDdsMS43MS0xLjcxIi8%2BPC9zdmc%2B) [![Écouter en direct](https://img.shields.io/badge/%C3%89couter_en_direct-22a9bd?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTkgMThWNWwxMi0ydjEzIi8%2BIDxjaXJjbGUgY3g9IjYiIGN5PSIxOCIgcj0iMyIvPiA8Y2lyY2xlIGN4PSIxOCIgY3k9IjE2IiByPSIzIi8%2BPC9zdmc%2B)](https://nova.ezagroup.fr/musique)

Tout ce qui se passe entre `/play` et le son dans ton salon. Pour s'en servir, le guide est [ici](../guides/musique.md).

[Le trajet](#le-trajet-dun-titre) · [Chercher](#1-chercher) · [La file](#2-la-file-dattente) · [Jouer](#3-jouer) · [Enchaîner](#4-enchaîner) · [Redémarrages](#quand-nova-redémarre) · [Pannes](#quand-quelque-chose-casse) · [Vie privée](#ce-qui-est-gardé)

## Le trajet d'un titre

```mermaid
flowchart TB
    P(["/play"]) --> R["Nova cherche<br/>le titre"]
    R --> F["File d'attente<br/>de ton serveur"]
    F --> L{{"Un des trois<br/>serveurs de musique"}}
    L --> S(["Ton salon vocal"])
    N["Nova"] -->|pause, volume, filtre| L
    L -->|titre fini, erreur| N
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class L nova
    class R,F,N part
    class S ok
```

Nova est le **chef d'orchestre** : elle choisit quoi jouer, et quand. Le son, lui, est fabriqué par des serveurs faits seulement pour ça : [les serveurs Lavalink](serveurs-lavalink.md).

## 1. Chercher

| Ce que tu donnes | Ce que fait Nova |
|---|---|
| **Des mots** | Elle les cherche sur YouTube et propose les bons titres pendant que tu écris |
| **Un lien YouTube** | Elle ouvre directement cette vidéo ou cette playlist |
| **Un lien Spotify** | Elle lit le titre et l'artiste, puis retrouve le morceau sur une source compatible : Spotify ne laisse pas les bots diffuser sa musique |
| **Une radio** | Elle se branche sur le flux en direct de la station |

Si un serveur de musique tarde à répondre à une recherche, Nova pose la même question à un autre et garde **la première réponse**. Un serveur dont la recherche marche mal passe derrière les autres, jusqu'à ce qu'il réussisse plusieurs tests de suite.

## 2. La file d'attente

Chaque serveur Discord a **sa propre file**. Elle retient l'ordre, qui a demandé quoi, la boucle et le mélange. Le panneau de musique en est l'image : un seul message, mis à jour, au lieu de dix.

Une grande playlist est chargée par petits groupes, pour ne pas bloquer la musique des autres. Un titre introuvable est réessayé, puis Nova dit combien il en manque.

## 3. Jouer

Le serveur de musique envoie le son **directement à Discord**, sans repasser par Nova. Si Nova est très demandée, la musique ne saccade donc pas.

Le volume et les filtres (bass boost, nightcore, 8D…) sont appliqués par le serveur de musique, sur le son lui-même.

## 4. Enchaîner

- **L'autoplay** part du dernier titre et en cherche de proches. Il écarte ceux déjà passés, les compilations et les versions modifiées.
- **Les paroles** arrivent avec l'heure de chaque ligne. Nova les fait avancer avec la chanson, et s'arrête si tu mets en pause.
- **Le mode 24/7** garde Nova dans le salon, même sans musique.
- **Personne dans le salon ?** La musique s'arrête après quelques minutes, pour ne pas jouer dans le vide.

## Quand Nova redémarre

Nova note régulièrement le titre, la position, la file, le volume et la boucle. La nouvelle version relit cette note et reprend là où tu en étais. [Les détails et les mesures](../projet/mises-a-jour.md).

## Quand quelque chose casse

| Le problème | Ce que fait Nova |
|---|---|
| Un serveur de musique tombe | La lecture passe sur un autre et reprend au même endroit |
| YouTube refuse **un** titre | Elle l'essaie ailleurs : c'est souvent la vidéo elle-même |
| YouTube refuse **plusieurs** titres au même serveur | Ce serveur est mis de côté un moment |
| Une recherche traîne | Un autre serveur répond à sa place |
| Discord coupe le vocal | Elle se reconnecte au même salon si le mode 24/7 est actif |

> [!NOTE]
> Une courte coupure reste possible au moment d'un relais. Et si une vidéo a été retirée ou bloquée partout, aucun serveur ne peut la lire.

## Ce qui est gardé

La page [Musique en direct](https://nova.ezagroup.fr/musique) montre les titres en cours, avec le nom du serveur Discord. Les personnes y restent **anonymes**, sauf si elles choisissent le contraire. Tout ce qui est gardé, et combien de temps : la [politique de confidentialité](https://nova.ezagroup.fr/confidentialite).

---

<div align="center">

[← Le site et les paiements](site.md) · [Tout le dossier](README.md) · [Les serveurs Lavalink →](serveurs-lavalink.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
