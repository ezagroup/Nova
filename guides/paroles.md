<img src="../images/entetes/guide-paroles.png" alt="Les paroles en direct" width="100%">

# Les paroles en direct

![Gratuit](https://img.shields.io/badge/Gratuit-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTIwIDYgOSAxN2wtNS01Ii8%2BPC9zdmc%2B) [![LRCLIB](https://img.shields.io/badge/LRCLIB-7c5cf0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0ibTExIDcuNjAxLTUuOTk0IDguMTlhMSAxIDAgMCAwIC4xIDEuMjk4bC44MTcuODE4YTEgMSAwIDAgMCAxLjMxNC4wODdMMTUuMDkgMTIiLz4gPHBhdGggZD0iTTE2LjUgMjEuMTc0QzE1LjUgMjAuNSAxNC4zNzIgMjAgMTMgMjBjLTIuMDU4IDAtMy45MjggMi4zNTYtNiAyLTIuMDcyLS4zNTYtMi43NzUtMy4zNjktMS41LTQuNSIvPiA8Y2lyY2xlIGN4PSIxNiIgY3k9IjciIHI9IjUiLz48L3N2Zz4%3D)](https://lrclib.net) ![/lyrics](https://img.shields.io/badge//lyrics-3a3d52?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEwIDhoLjAxIi8%2BIDxwYXRoIGQ9Ik0xMiAxMmguMDEiLz4gPHBhdGggZD0iTTE0IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik0xNiAxMmguMDEiLz4gPHBhdGggZD0iTTE4IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik02IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik03IDE2aDEwIi8%2BIDxwYXRoIGQ9Ik04IDEyaC4wMSIvPiA8cmVjdCB3aWR0aD0iMjAiIGhlaWdodD0iMTYiIHg9IjIiIHk9IjQiIHJ4PSIyIi8%2BPC9zdmc%2B)

`/lyrics` affiche les paroles du titre en cours, et la carte **avance toute seule** avec la musique. De quoi improviser un karaoké.

<img src="../images/captures/paroles.png" alt="Les paroles qui suivent la chanson" width="760">

## Deux façons de les ouvrir

| Tu utilises | Qui les voit |
|---|---|
| `/lyrics` | Tout le salon. Un seul karaoké à la fois par serveur |
| Le bouton **Paroles** du panneau | Toi seulement |

Pour un autre titre que celui en cours : `/lyrics titre:`.

## Ce qui se passe pendant la chanson

```mermaid
flowchart LR
    A["Le titre<br/>démarre"] --> B{{"Paroles avec<br/>les heures ?"}}
    B -->|oui| C["Elles suivent<br/>la chanson"]
    B -->|"sans heures"| D["Le texte,<br/>page par page"]
    B -->|introuvables| E["Nova le dit, et<br/>attend le suivant"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class B nova
    class A,D part
    class C ok
    class E stop
```

- **Tu mets en pause** : les paroles s'arrêtent aussi.
- **Le titre change** : la carte passe au suivant toute seule.
- **Nova redémarre** : les boutons marchent encore.

## Pourquoi c'est parfois décalé, ou absent ?

Les paroles viennent de [LRCLIB](https://lrclib.net), une base libre remplie par des passionnés. Elles sont calées sur **une** version de la chanson. Une version live, accélérée ou remixée ne tombera donc pas juste.

Un titre récent ou peu connu peut manquer. Tu peux l'ajouter toi-même sur LRCLIB : tout le monde en profitera.

---

<div align="center">

[← Les playlists](playlists.md) · [Tous les guides](README.md) · [La musique ne marche pas ? →](depannage-musique.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
