<img src="../images/entetes/securite-coins.png" alt="Les coins, sans triche" width="100%">

# Les coins, sans triche

Les coins n'ont aucune valeur en euros et ne s'achètent pas. Mais une économie où l'on peut tricher n'amuse personne.

## Le double clic

L'attaque classique : lancer deux achats exactement au même moment, pour payer une seule fois. Nova enregistre le mouvement et sa ligne d'historique **ensemble, ou pas du tout**, et un solde ne peut pas passer sous zéro.

```mermaid
flowchart LR
    A(["Deux clics<br/>au même instant"]) --> B{{"Un seul passe<br/>à la fois"}}
    B --> C(["Le premier<br/>est payé"])
    B --> X["Le second voit<br/>le vrai solde"]
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class B nova
    class C ok
    class X part
```

L'audit a essayé 11 actions, avec 24 clics simultanés chacune : aucun coin en trop.

## Gagner sans rien faire

- Les gains de messages et de vocal ont un plafond, choisi par les admins.
- La récompense du jour et les missions ne se prennent qu'une fois.

## Quand quelque chose rate

- Discord refuse de donner un rôle acheté ? **Les coins sont rendus tout de suite.**
- Une cagnotte n'atteint pas son but ? **Tout le monde est remboursé.**

## Qui peut changer un solde

Les administrateurs du serveur, pour leur serveur seulement. Chaque changement laisse une ligne dans l'historique.

---

<div align="center">

[← Les données](donnees.md) · [Tout le dossier](README.md) · [Les tickets →](tickets.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
