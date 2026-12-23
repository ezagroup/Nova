<img src="../images/entetes/coulisses-panneaux.png" alt="Les cartes et les boutons" width="100%">

# Les cartes et les boutons

[![discord.py](https://img.shields.io/badge/discord.py-5865f2?style=flat-square&logo=discord&logoColor=white)](https://discordpy.readthedocs.io) [![Pillow](https://img.shields.io/badge/Pillow-c24fd0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3Qgd2lkdGg9IjE4IiBoZWlnaHQ9IjE4IiB4PSIzIiB5PSIzIiByeD0iMiIgcnk9IjIiLz4gPGNpcmNsZSBjeD0iOSIgY3k9IjkiIHI9IjIiLz4gPHBhdGggZD0ibTIxIDE1LTMuMDg2LTMuMDg2YTIgMiAwIDAgMC0yLjgyOCAwTDYgMjEiLz48L3N2Zz4%3D)](https://python-pillow.org) ![Une carte, pas dix messages](https://img.shields.io/badge/Une_carte%2C_pas_dix_messages-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTIwIDYgOSAxN2wtNS01Ii8%2BPC9zdmc%2B)

Beaucoup de bots répondent par une avalanche de messages. Nova a une règle : **une seule carte, qui change**.

<img src="../images/captures/config.png" alt="La carte /config" width="520">

## Ce qui se passe quand tu cliques

```mermaid
flowchart LR
    A(["Ton clic"]) --> B{{"As-tu<br/>le droit ?"}}
    B -->|non| C["Un mot discret,<br/>pour toi seul"]
    B -->|oui| D["Nova agit"]
    D --> E(["La même carte<br/>se met à jour"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class B nova
    class D part
    class E ok
    class C stop
```

**Les droits sont vérifiés à chaque clic**, pas seulement à l'ouverture. Si tu perds ton rôle pendant que le panneau est ouvert, les boutons ne marchent plus pour toi.

## Les règles de la maison

| Règle | Pourquoi |
|---|---|
| **Le résultat s'affiche dans la carte** | Le salon reste propre |
| **On montre avant de valider** | Un aperçu évite bien des erreurs |
| **Ce qui efface demande une confirmation** | Un doigt qui glisse, ça arrive |
| **Un message d'erreur dit quoi faire** | « Il me manque la permission Gérer les rôles » vaut mieux que « Erreur » |
| **Les membres ont leur photo et leur badge** | On sait tout de suite de qui on parle |

## Des boutons qui survivent

Nova est mise à jour souvent. Un panneau posé dans un salon doit continuer de marcher **après** : chaque bouton contient de quoi retrouver son action, sans dépendre de la mémoire de Nova. Une carte très ancienne peut quand même te demander de relancer la commande.

## Aller vite

Discord laisse **trois secondes** à un bot pour réagir. Nova met en général moins d'une milliseconde de son côté ; le reste est le trajet jusqu'à Discord. En décembre, les panneaux principaux sont passés de deux échanges à un seul, environ 30 % plus vite. [Les mesures](../audits/vitesse-2026-12/README.md)

## Les images

Cartes de bienvenue, statut, cartes de serveur : elles sont **dessinées par Nova** au moment où il faut, avec Pillow. C'est pour ça que ton pseudo et ta photo y sont à jour.

---

<div align="center">

[← Les données et les sauvegardes](donnees.md) · [Tout le dossier](README.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
