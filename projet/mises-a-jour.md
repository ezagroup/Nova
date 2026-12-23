<img src="../images/entete-mises-a-jour.png" alt="Des mises à jour en continu" width="100%">

# Des mises à jour en continu

Il n'y a **pas de Nova V1, V2 ou V3**. Nova avance en continu : dès qu'une amélioration est prête et vérifiée, elle part en ligne, parfois plusieurs fois par jour.

## Ce que ça change pour toi

- **Tu n'installes rien.** Tous les serveurs ont la même Nova, au même moment.
- **Un bug se corrige vite**, sans attendre la prochaine grande version.
- **Nova peut redémarrer à tout moment**, même pendant que tu écoutes de la musique. C'est voulu, et c'est pour ça que la reprise a été autant travaillée.

## Le trajet d'une mise à jour

```mermaid
flowchart TB
    A(["Une idée<br/>ou un bug"]) --> B["Le changement<br/>est écrit"]
    B --> C{{"Vérifications<br/>automatiques"}}
    C -->|un problème| B
    C -->|tout va bien| D["La nouvelle Nova démarre<br/>à côté de l'ancienne"]
    D --> E["Elle prend la main"]
    E --> F(["Ta musique<br/>reprend"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class C nova
    class B,D part
    class E ok
```

Si la nouvelle version ne démarre pas, l'ancienne reste en ligne. C'est déjà arrivé, et l'ancienne a continué de répondre.

## La musique revient en général en moins de 3 secondes

Pendant qu'une musique joue, Nova note sans arrêt le titre, la position, la file, le volume et les réglages. Quand la nouvelle version prend la main, elle se reconnecte au salon et reprend **au même endroit**.

Les six reprises mesurées le matin du 23 décembre 2026, entre le moment où l'ancienne Nova lâche le salon et celui où la nouvelle relance le titre :

| Reprise | 1 | 2 | 3 | 4 | 5 | 6 |
|---|--:|--:|--:|--:|--:|--:|
| **Temps** | 1,8 s | 3,1 s | 5,2 s | 0,7 s | 1,7 s | 2,9 s |

> [!NOTE]
> Moins de 3 secondes, c'est le but, pas une promesse. Ça peut être plus long si Discord ou la source du titre répond lentement, ou si beaucoup de serveurs écoutent en même temps.

| Pendant un redémarrage | Ce qui se passe |
|---|---|
| **Musique** | Reprend au même endroit, avec la file |
| **Radio** | Se relance là où des membres écoutaient |
| **Mode 24/7** | Nova revient dans le salon |
| **Panneaux et boutons** | Continuent de marcher |
| **Tickets, coins, réglages** | Rien n'est perdu, tout est en base de données |
| **Conversation vocale avec l'IA** | S'arrête : relance-la avec `/ia` |

## Comment savoir quelle Nova tourne ?

- [nova.ezagroup.fr/version](https://nova.ezagroup.fr/version) montre la version en ligne et les derniers changements.
- [Les nouveautés](https://nova.ezagroup.fr/nouveautes) racontent ce qui compte vraiment.
- [Les étapes publiées ici](../../../releases) portent une **date**, pas un numéro.

---

<div align="center">

[← L'arborescence](arborescence.md) · [Tout le dossier](README.md) · [L'histoire de Nova →](histoire.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
