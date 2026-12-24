<img src="../images/entetes/coulisses-securite.png" alt="La sécurité, vue de l'intérieur" width="100%">

# La sécurité, vue de l'intérieur

![Journal d’audit en direct](https://img.shields.io/badge/Journal_d%E2%80%99audit_en_direct-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTIuMDYyIDEyLjM0OGExIDEgMCAwIDEgMC0uNjk2IDEwLjc1IDEwLjc1IDAgMCAxIDE5Ljg3NiAwIDEgMSAwIDAgMSAwIC42OTYgMTAuNzUgMTAuNzUgMCAwIDEtMTkuODc2IDAiLz4gPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMyIvPjwvc3ZnPg%3D%3D) ![Équipe anti-raid](https://img.shields.io/badge/%C3%89quipe_anti--raid-c0392b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTcgMTh2LTZhNSA1IDAgMSAxIDEwIDB2NiIvPiA8cGF0aCBkPSJNNSAyMWExIDEgMCAwIDAgMSAxaDEyYTEgMSAwIDAgMCAxLTF2LTFhMiAyIDAgMCAwLTItMkg3YTIgMiAwIDAgMC0yIDJ6Ii8%2BIDxwYXRoIGQ9Ik0yMSAxMmgxIi8%2BIDxwYXRoIGQ9Ik0xOC41IDQuNSAxOCA1Ii8%2BIDxwYXRoIGQ9Ik0yIDEyaDEiLz4gPHBhdGggZD0iTTEyIDJ2MSIvPiA8cGF0aCBkPSJtNC45MjkgNC45MjkuNzA3LjcwNyIvPiA8cGF0aCBkPSJNMTIgMTJ2NiIvPjwvc3ZnPg%3D%3D) ![Discord](https://img.shields.io/badge/Discord-5865f2?style=flat-square&logo=discord&logoColor=white)

Le guide pour l'activer est [ici](../guides/securite.md). Cette page explique ce qui se passe derrière. Pour tout savoir, sujet par sujet : [le dossier de sécurité](../securite/README.md), 20 pages.

## Pendant une attaque

```mermaid
flowchart TB
    A(["Beaucoup d'arrivées<br/>d'un coup"]) --> B{{"Mode raid"}}
    B --> C["Invitations<br/>en pause"]
    B --> D["Alerte avec<br/>des boutons"]
    B --> E["Le cahier du raid<br/>s'ouvre"]
    D --> F["Expulser les arrivants,<br/>en un clic"]
    D --> G["Équipe anti-raid<br/>de Nova prévenue"]
    E --> H(["Récit complet<br/>envoyé à la fin"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class B nova
    class C,D,E,F part
    class G ok
```

## Les règles que Nova s'impose

- **Rien ne s'active tout seul.** Un admin choisit chaque protection.
- **Dans le doute, elle prévient** au lieu de punir.
- **Elle dit quand elle n'a pas pu agir**, et pourquoi : un rôle trop haut, une permission manquante.
- **Une mise à jour ne laisse rien de bloqué.** Un mode raid ou un salon ralenti commencé avant un redémarrage se termine normalement après.
- **Ce que tu testes est ce qui arrivera.** « Essayer un message » passe par la vraie vérification.

## Qui a le droit de faire quoi

- **Les droits sont vérifiés par Nova**, à l'ouverture d'un panneau puis à chaque clic. Quelqu'un qui perd son rôle perd ses accès aussitôt.
- **La hiérarchie est respectée** : un modérateur ne peut pas avertir quelqu'un de plus haut placé que lui.
- **Un rôle avec des pouvoirs n'est jamais donné automatiquement.**
- **Un lien donné par un membre est contrôlé** avant d'être ouvert.

## Ce qui a été vérifié

En décembre 2026, 3 271 essais sur le bot et 246 sur le site. **21 failles corrigées.** Le rapport est public : [l'audit de sécurité](../audits/securite-2026-12/README.md).

## Ce que voit l'équipe Nova

L'équipe anti-raid voit **des nombres, jamais la liste de tes membres**. Elle ne peut agir sur ton serveur qu'avec l'accord du propriétaire, donné d'avance ou pour ce raid seulement. Tout ce qu'elle fait est annoncé dans ton salon d'alertes.

Le cahier du raid ne contient pas les messages des membres, sauf ceux que Nova a arrêtés.

---

<div align="center">

[Tout le dossier](README.md) · [Les tickets →](tickets.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
