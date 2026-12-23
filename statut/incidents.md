<img src="../images/entetes/statut-incidents.png" alt="Pendant un incident" width="100%">

# Pendant un incident

[![Voir les incidents](https://img.shields.io/badge/Voir_les_incidents-c98a12?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0ibTIxLjczIDE4LTgtMTRhMiAyIDAgMCAwLTMuNDggMGwtOCAxNEEyIDIgMCAwIDAgNCAyMWgxNmEyIDIgMCAwIDAgMS43My0zIi8%2BIDxwYXRoIGQ9Ik0xMiA5djQiLz4gPHBhdGggZD0iTTEyIDE3aC4wMSIvPjwvc3ZnPg%3D%3D)](https://nova.ezagroup.fr/status) [![Forum des incidents](https://img.shields.io/badge/Forum_des_incidents-3f7fe0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTcuOSAyMEE5IDkgMCAxIDAgNCAxNi4xTDIgMjJaIi8%2BPC9zdmc%2B)](https://discord.gg/rjuRmGbFrP)

Un incident, c'est un problème qui touche plusieurs personnes. Il a un numéro, des étapes datées et des messages de l'équipe.

## Les quatre étapes

```mermaid
flowchart LR
    A["Investigation"] --> B["Identifié"] --> C["Surveillance"] --> D(["Résolu"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class A stop
    class B nova
    class C part
    class D ok
```

| Étape | Ce que l'équipe sait |
|---|---|
| **Investigation** | Le problème est connu, on cherche d'où il vient |
| **Identifié** | La cause est trouvée, la réparation est en cours |
| **Surveillance** | C'est réparé, on vérifie que ça tient |
| **Résolu** | C'est fini |

## La gravité

| Niveau | En clair |
|---|---|
| **Mineur** | Nova reste utilisable, avec quelques ratés possibles |
| **Majeur** | Une partie de Nova ne marche plus, ou marche mal |
| **Critique** | Nova est indisponible, ou presque |

## Qui ouvre un incident ?

- **Nova, toute seule**, quand elle repère une panne de la musique ou de l'IA.
- **L'équipe**, pour tout le reste.

Il apparaît en même temps sur [la page de statut](https://nova.ezagroup.fr/status) et dans le forum des incidents du [serveur support](https://discord.gg/rjuRmGbFrP). S'il est important, il est aussi annoncé dans le salon des nouveautés des serveurs.

## Ce que tu peux faire

1. **Regarde la page de statut.** Si ton problème y est, on est déjà dessus.
2. **Lis le dernier message.** Il dit souvent ce qui marche encore.
3. **Attends avant de tout réinstaller.** Retirer Nova de ton serveur ne répare rien, et ferait perdre du temps.
4. **Rien n'est signalé ?** Tape `/report`, ou `/sos` si c'est urgent. [Comment bien signaler](../guides/signaler.md)

## Une panne, ce n'est pas toujours Nova

| Ce que tu vois | La cause la plus probable |
|---|---|
| Aucun bot ne répond | Discord |
| **Un seul** titre ne se lance pas | La vidéo est bloquée ou retirée |
| La musique ne marche plus du tout | Les serveurs de musique, ou YouTube |
| L'IA répond « très demandée » | Le fournisseur de l'IA est surchargé |
| Une commande dit « n'a pas répondu » | Nova redémarre, réessaie dans quelques secondes |

## Et une maintenance ?

C'est un arrêt **choisi**, pour un gros changement. Elle est annoncée, affichée en bleu, et ne compte pas comme une panne. La plupart des mises à jour n'en ont pas besoin : [Nova se met à jour sans s'arrêter](../projet/mises-a-jour.md).

---

<div align="center">

[← Les serveurs de musique](serveurs-de-musique.md) · [Tout le dossier](README.md) · [Qui surveille Nova ? →](surveillance.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
