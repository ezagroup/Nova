<img src="../images/entete-coulisses-economie.png" alt="Les coins, vus de l'intérieur" width="100%">

# Les coins, vus de l'intérieur

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&labelColor=15172a&logo=postgresql&logoColor=white) ![Rien en double](https://img.shields.io/badge/Rien_en_double-2f9e5b?style=flat-square&labelColor=15172a&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTIwIDEzYzAgNS0zLjUgNy41LTcuNjYgOC45NWExIDEgMCAwIDEtLjY3LS4wMUM3LjUgMjAuNSA0IDE4IDQgMTNWNmExIDEgMCAwIDEgMS0xYzIgMCA0LjUtMS4yIDYuMjQtMi43MmExLjE3IDEuMTcgMCAwIDEgMS41MiAwQzE0LjUxIDMuODEgMTcgNSAxOSA1YTEgMSAwIDAgMSAxIDF6Ii8%2BIDxwYXRoIGQ9Im05IDEyIDIgMiA0LTQiLz48L3N2Zz4%3D) ![Jamais vendus](https://img.shields.io/badge/Jamais_vendus-c98a12?style=flat-square&labelColor=15172a&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPGNpcmNsZSBjeD0iOCIgY3k9IjgiIHI9IjYiLz4gPHBhdGggZD0iTTE4LjA5IDEwLjM3QTYgNiAwIDEgMSAxMC4zNCAxOCIvPiA8cGF0aCBkPSJNNyA2aDF2NCIvPiA8cGF0aCBkPSJtMTYuNzEgMTMuODguNy43MS0yLjgyIDIuODIiLz48L3N2Zz4%3D)

Le guide est [ici](../guides/economie.md).

```mermaid
flowchart TB
    A["Récompense du jour"] --> W{{"Ton solde<br/>sur ce serveur"}}
    B["Discuter et parler"] --> W
    C["Missions, bump, votes"] --> W
    W --> D["Boutique"]
    W --> E["Cadeau"]
    W --> F["Cagnotte"]
    F -->|objectif raté| W
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class W nova
    class A,B,C,D,E,F part
```

## Pas de coins perdus, pas de coins en double

- **Un mouvement et sa ligne d'historique** partent ensemble, ou pas du tout.
- **Un solde ne passe jamais sous zéro.** Deux clics au même moment ne donnent rien en double.
- **Une cagnotte ratée rend tout.**

## Contre la triche et pour la vie privée

- Les gains ont **des limites**, que les admins règlent.
- Pour compter l'activité, Nova garde **un nombre de minutes**, jamais le contenu des messages.
- Les coins **ne s'achètent pas** et n'ont aucune valeur en euros.

---

<div align="center">

[← Les tickets](tickets.md) · [Tout le dossier](README.md) · [Le site et les paiements →](site.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
