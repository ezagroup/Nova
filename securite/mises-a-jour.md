<img src="../images/entetes/securite-mises-a-jour.png" alt="Mettre à jour sans rien casser" width="100%">

# Mettre à jour sans rien casser

Nova change souvent, parfois plusieurs fois par jour. Chaque changement est une occasion de créer un problème, alors il passe par le même chemin.

```mermaid
flowchart LR
    A(["Un changement"]) --> B["Essayé sur<br/>une copie"]
    B --> C{{"Plus de<br/>1 200 tests"}}
    C -->|"Un seul échoue"| X["Rien ne part"]
    C -->|"Tous passent"| D["Mise en ligne"]
    D --> E(["Journaux<br/>relus"])
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class C nova
    class B,D part
    class E ok
    class X stop
```

## Des tests qui se souviennent

Quand une faille est corrigée, on écrit un test qui refait l'attaque. Si une modification rouvre la porte un jour, le test échoue avant la mise en ligne.

Certains tests surveillent des règles entières : par exemple, aucune commande ne doit compter seulement sur Discord pour vérifier un droit.

## Passer d'une version à l'autre

Pendant une minute, l'ancienne et la nouvelle Nova tournent ensemble. **Une seule a le droit d'agir** : sinon, une sanction partirait deux fois. La nouvelle prend la main quand elle est prête. Si elle ne démarre pas, l'ancienne continue.

## Ce qui reprend après

La musique, les tickets, un mode raid en cours, un salon ralenti : tout est noté, et reprend là où c'était.

## Les programmes des autres

Nova utilise des bibliothèques écrites par d'autres. Elles sont vérifiées pendant les audits, et mises à jour quand une faille y est corrigée. Une mise à jour qui casserait autre chose est testée avant.

---

<div align="center">

[← Ce que l'équipe Nova peut faire](equipe.md) · [Tout le dossier](README.md) · [Rester debout →](pannes.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
