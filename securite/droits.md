<img src="../images/entetes/securite-droits.png" alt="Les droits, vérifiés à chaque clic" width="100%">

# Les droits, vérifiés à chaque clic

C'est la partie la plus testée de Nova, parce que c'est là que l'audit de décembre a trouvé le plus de failles.

## Le trajet d'un clic

```mermaid
flowchart LR
    A(["Quelqu'un clique"]) --> B{{"Nova regarde<br/>ses droits<br/>maintenant"}}
    B -->|"Il a le droit"| C["Et la personne visée<br/>est-elle en dessous ?"]
    B -->|"Non"| X["Refusé,<br/>avec la raison"]
    C -->|"Oui"| D(["L'action part"])
    C -->|"Non"| X
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class B nova
    class C part
    class D ok
    class X stop
```

Nova ne se souvient pas des droits que tu avais en ouvrant un panneau : elle les relit au moment du clic. Quelqu'un qui perd son rôle ne peut plus rien faire avec une carte restée ouverte.

## Les règles

- **Nova vérifie elle-même.** Discord cache certaines commandes aux membres, mais ça ne suffit pas : la vérification est refaite de notre côté.
- **La hiérarchie compte.** Un modérateur ne peut pas sanctionner quelqu'un de plus haut placé que lui.
- **Le bon salon.** Gérer un salon ne permet pas d'en verrouiller un autre.
- **Un panneau a un propriétaire.** Une carte ouverte pour toi ne répond pas aux autres.
- **Un rôle qui a des pouvoirs n'est jamais donné tout seul**, ni à l'arrivée, ni après le règlement. Sinon, il suffirait de rejoindre un serveur pour en prendre le contrôle.

## Les boutons publics

Certains boutons sont faits pour tout le monde : écouter une playlist, voter, ouvrir un ticket. Ils passent par les mêmes contrôles que les commandes : personne exclue de Nova, serveur en pause, maintenance.

## Comment on sait que ça marche

Pendant l'audit, 1 477 boutons, menus et fenêtres ont été essayés avec des profils qui n'auraient pas dû y arriver. Depuis, des tests automatiques refont les vérifications importantes. [Le rapport](../audits/securite-2026-12/README.md)

---

<div align="center">

[← Contre quoi Nova se protège](menaces.md) · [Tout le dossier](README.md) · [Pendant un raid →](raids.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
