<img src="../images/entetes/securite-raids.png" alt="Pendant un raid" width="100%">

# Pendant un raid

Un raid, c'est beaucoup de comptes qui arrivent d'un coup pour tout casser. L'important est d'aller vite, sans punir ceux qui n'ont rien fait.

```mermaid
flowchart LR
    A(["Beaucoup<br/>d'arrivées"]) --> B{{"Mode raid"}}
    B --> C["Invitations<br/>en pause"]
    B --> D["Alerte avec<br/>des boutons"]
    B --> E["Le cahier du raid<br/>s'ouvre"]
    D --> F(["Expulser les arrivants<br/>en un clic"])
    E --> G(["Récit complet<br/>à la fin"])
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class B nova
    class C,D,E part
    class F,G ok
```

## Ce qui se passe

1. **Nova repère la vague.** L'admin choisit à partir de combien d'arrivées elle réagit.
2. **Elle ferme la porte.** Les invitations sont mises en pause, si l'option est active.
3. **Elle prévient l'équipe du serveur**, avec des boutons pour agir tout de suite.
4. **Elle note tout** dans un cahier : arrivées, départs, actions des modérateurs, décisions de Nova.
5. **Elle rouvre toute seule** quand le mode raid se termine.

## Et si Nova redémarre au milieu ?

Le mode raid est enregistré. Après le redémarrage, elle le reprend et le termine normalement : ton serveur ne reste pas fermé. Elle relit aussi le journal de Discord pour compléter le cahier.

## Appeler du renfort

Un bouton appelle l'équipe anti-raid de Nova. Elle voit **des nombres, jamais la liste de tes membres**. Pour agir sur ton serveur, il lui faut l'accord du propriétaire. Tout ce qu'elle fait est annoncé dans ton salon d'alertes.

## Les autres protections d'arrivée

| Protection | Ce qu'elle regarde |
|---|---|
| **Comptes récents** | Un compte Discord créé il y a peu |
| **Allers-retours** | Quelqu'un qui arrive et repart en boucle |
| **Anti-bot** | Un bot ajouté par quelqu'un qui n'est pas admin |

Pour les comptes récents, Nova conseille de prévenir plutôt que de punir : un vrai nouveau peut aussi être concerné.

---

<div align="center">

[← Les droits, vérifiés à chaque clic](droits.md) · [Tout le dossier](README.md) · [Quand un admin est piraté →](compte-pirate.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
