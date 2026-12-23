<img src="../images/entete-coulisses-economie.png" alt="Les coins, vus de l'intérieur" width="100%">

# Les coins, vus de l'intérieur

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
