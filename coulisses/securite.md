<img src="../images/entete-coulisses-securite.png" alt="La sécurité, vue de l'intérieur" width="100%">

# La sécurité, vue de l'intérieur

Le guide pour l'activer est [ici](../guides/securite.md). Cette page explique ce qui se passe derrière.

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

## Ce que voit l'équipe Nova

L'équipe anti-raid voit **des nombres, jamais la liste de tes membres**. Elle ne peut agir sur ton serveur qu'avec l'accord du propriétaire, donné d'avance ou pour ce raid seulement. Tout ce qu'elle fait est annoncé dans ton salon d'alertes.

Le cahier du raid ne contient pas les messages des membres, sauf ceux que Nova a arrêtés.

---

<div align="center">

[Tout le dossier](README.md) · [Les tickets →](tickets.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
