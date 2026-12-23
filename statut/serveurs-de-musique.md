<img src="../images/entetes/statut-musique.png" alt="Le statut des serveurs de musique" width="100%">

# Le statut des serveurs de musique

<a href="https://status-lavalink.ezagroup.org"><picture><source media="(prefers-color-scheme: dark)" srcset="../marque/nova-lavalink-blanc.svg"><img src="../marque/nova-lavalink-noir.svg" height="46" alt="Nova Lavalink"></picture></a>

[![Lavalink](https://img.shields.io/badge/Lavalink-ff7139?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTkgMThWNWwxMi0ydjEzIi8%2BIDxjaXJjbGUgY3g9IjYiIGN5PSIxOCIgcj0iMyIvPiA8Y2lyY2xlIGN4PSIxOCIgY3k9IjE2IiByPSIzIi8%2BPC9zdmc%2B)](https://lavalink.dev) [![La page commune](https://img.shields.io/badge/La_page_commune-22a9bd?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3Qgd2lkdGg9IjIwIiBoZWlnaHQ9IjgiIHg9IjIiIHk9IjIiIHJ4PSIyIiByeT0iMiIvPjxyZWN0IHdpZHRoPSIyMCIgaGVpZ2h0PSI4IiB4PSIyIiB5PSIxNCIgcng9IjIiIHJ5PSIyIi8%2BPGxpbmUgeDE9IjYiIHgyPSI2LjAxIiB5MT0iNiIgeTI9IjYiLz48bGluZSB4MT0iNiIgeDI9IjYuMDEiIHkxPSIxOCIgeTI9IjE4Ii8%2BPC9zdmc%2B)](https://status-lavalink.ezagroup.org) ![Un test toutes les 10 minutes](https://img.shields.io/badge/Un_test_toutes_les_10_minutes-3f7fe0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPGxpbmUgeDE9IjEwIiB4Mj0iMTQiIHkxPSIyIiB5Mj0iMiIvPiA8bGluZSB4MT0iMTIiIHgyPSIxNSIgeTE9IjE0IiB5Mj0iMTEiLz4gPGNpcmNsZSBjeD0iMTIiIGN5PSIxNCIgcj0iOCIvPjwvc3ZnPg%3D%3D)

La musique ne sort pas de Nova, mais de [trois serveurs Lavalink](../coulisses/serveurs-lavalink.md). Ils ont leurs propres pages, qui marchent même si Nova est arrêtée.

## La page commune

<img src="../images/captures/statut-lavalink.png" alt="La page commune des trois serveurs de musique" width="100%">

[status-lavalink.ezagroup.org](https://status-lavalink.ezagroup.org) montre les trois côte à côte :

| En haut de la page | Ce que ça compte |
|---|---|
| **Serveurs en ligne** | Combien répondent, sur trois |
| **Musiques en cours** | Les titres joués à cet instant |
| **Salons vocaux** | Les salons où Nova est connectée, avec ou sans musique |
| **Tests réussis** | Le dernier essai de chaque source, sur chaque serveur |

## La page de chaque serveur

<img src="../images/captures/statut-serveur-3.png" alt="La page du serveur 3, dans l'Ohio" width="100%">

Chaque serveur a la sienne, avec **son** numéro, **son** emplacement et **son** historique :

| Serveur | Où il est | Sa page |
|---|---|---|
| **1** | Oregon, États-Unis | [lavalink-1.ezagroup.org](https://lavalink-1.ezagroup.org) |
| **2** | Virginie, États-Unis | [lavalink-2.ezagroup.org](https://lavalink-2.ezagroup.org) |
| **3** | Ohio, États-Unis | [lavalink-3.ezagroup.org](https://lavalink-3.ezagroup.org) |

> [!TIP]
> Envie de les mettre en panne, pour de faux ? [Prends les commandes](https://nova.ezagroup.fr/nouveautes/Serveurs3#essai) sur le site.

## Les tests de lecture

Toutes les dix minutes, chaque serveur s'interroge lui-même :

| Test | Ce qu'il vérifie | S'il rate |
|---|---|---|
| **YouTube : recherche** | Trouver un titre avec des mots | Nova cherche sur un autre serveur |
| **YouTube : vidéo précise** | Ouvrir une vidéo avec son lien | Les liens passent par un autre serveur |
| **Spotify : titre** | Lire un lien Spotify | Nova cherche le titre par son nom |
| **SoundCloud** | Rien pour l'instant | La source est **en veille**, c'est normal |

> [!IMPORTANT]
> **Un test vert ne prouve pas tout.** Il dit que le serveur *trouve* le titre, pas que le son arrive dans ton salon. Ça nous est arrivé : tests verts, et YouTube qui refusait la vraie lecture. Nova surveille donc aussi les écoutes réelles, et change de serveur si l'une échoue.

## Les états

```mermaid
flowchart LR
    A["En ligne"] -->|"une source<br/>rate"| B["Perturbé"]
    B -->|"ça repart"| A
    A -->|"ne répond<br/>plus"| C["En panne"]
    C -->|"stable de<br/>nouveau"| A
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class A ok
    class B nova
    class C stop
```

**Un serveur en panne ne veut pas dire plus de musique.** Les deux autres prennent le relais. Il faudrait que les trois tombent pour passer sur le serveur public de secours.

## Les autres chiffres

- **Démarré depuis** : le temps depuis le dernier redémarrage. Un petit chiffre est normal après une mise à jour.
- **Mémoire** et **processeur** : la place et l'effort utilisés. Un processeur qui monte un instant n'a rien d'inquiétant.
- **Lecteurs connectés** : les salons vocaux ouverts sur ce serveur.

---

<div align="center">

[← Lire la page](lire-la-page.md) · [Tout le dossier](README.md) · [Pendant un incident →](incidents.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
