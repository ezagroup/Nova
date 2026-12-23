<img src="../images/entetes/projet-journee.png" alt="Une journée de Nova" width="100%">

# Une journée de Nova

![24 h sur 24](https://img.shields.io/badge/24_h_sur_24-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPGxpbmUgeDE9IjEwIiB4Mj0iMTQiIHkxPSIyIiB5Mj0iMiIvPiA8bGluZSB4MT0iMTIiIHgyPSIxNSIgeTE9IjE0IiB5Mj0iMTEiLz4gPGNpcmNsZSBjeD0iMTIiIGN5PSIxNCIgcj0iOCIvPjwvc3ZnPg%3D%3D) ![Heure de Paris](https://img.shields.io/badge/Heure_de_Paris-3a3d52?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMTAiLz4gPHBhdGggZD0iTTEyIDJhMTQuNSAxNC41IDAgMCAwIDAgMjAgMTQuNSAxNC41IDAgMCAwIDAtMjAiLz4gPHBhdGggZD0iTTIgMTJoMjAiLz48L3N2Zz4%3D)

Nova ne dort pas, mais elle a ses habitudes.

| Heure | Ce qui se passe |
|---|---|
| **Minuit** | Les compteurs du jour repartent : messages d'IA et temps d'écoute vocale |
| **Vers 5 h** | Un redémarrage de quelques secondes, pour des connexions toutes neuves |
| **La nuit** | Une copie complète de la base de données |
| **À l'heure que tu as choisie** | Tes messages programmés partent |
| **N'importe quand** | Une mise à jour, parfois plusieurs dans la journée |

## Et en continu

| Rythme | Quoi |
|---|---|
| **En direct** | Les commandes, la musique, les protections |
| **Toutes les quelques secondes** | La position de ta musique est notée, au cas où |
| **Toutes les 30 secondes** | Le titre en cours à la radio, si la station l'envoie |
| **Toutes les 3 minutes** | Better Stack vérifie de l'extérieur que tout répond |
| **Toutes les 5 minutes** | Le salon de statut du serveur support se met à jour |
| **Toutes les 10 minutes** | Les serveurs de musique se testent |

## Le redémarrage de 5 heures

Un programme qui tourne des semaines finit par s'encrasser. Nova repart donc à neuf chaque nuit, quand presque personne n'écoute.

```mermaid
flowchart LR
    A(["5 h"]) --> B{{"De la musique<br/>joue ?"}}
    B -->|non| C["Redémarrage"]
    B -->|oui| D["Elle attend la fin,<br/>une heure au plus"]
    D --> C
    C --> E(["Les salons 24/7<br/>et les radios reviennent"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class B nova
    class C,D part
    class E ok
```

## Une journée pas comme les autres

Le **23 décembre 2026**, Nova a reçu en une seule journée une énorme mise à jour, deux audits, une documentation refaite, un troisième serveur de musique et des pages de statut toutes neuves. [Toute l'histoire](histoire.md)

---

<div align="center">

[← Et si un service tombe ?](services.md) · [Tout le dossier](README.md) · [Aider Nova →](contribuer.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
