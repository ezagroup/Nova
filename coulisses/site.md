<img src="../images/entete-coulisses-site.png" alt="Le site et les paiements" width="100%">

# Le site et les paiements

[nova.ezagroup.fr](https://nova.ezagroup.fr) n'est pas un site à part : c'est Nova elle-même qui l'affiche. Un réglage changé dans Discord se voit donc tout de suite sur le site.

## Se connecter

```mermaid
flowchart LR
    A(["Mon compte"]) --> B["Page officielle<br/>de Discord"]
    B --> C{{"Tu acceptes"}}
    C --> D(["Connecté"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class C nova
    class B part
```

Nova ne voit jamais ton mot de passe. Vérifie toujours que l'adresse commence par `discord.com` avant d'accepter.

## Payer

```mermaid
flowchart TB
    A(["Tu choisis<br/>une offre"]) --> B["Formulaire Stripe,<br/>dans la page"]
    B --> C{{"Stripe vérifie<br/>et encaisse"}}
    C -->|confirmé| D["Nova active<br/>l'offre"]
    D --> E(["Reçu dans<br/>Mon compte"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class C nova
    class B part
    class D ok
```

Le numéro de ta carte va **directement chez Stripe**. Nova reçoit seulement la confirmation.

## Ce qui est public et en direct

| Page | Ce qu'elle montre |
|---|---|
| [Statut](https://nova.ezagroup.fr/status) | L'état de chaque service, et les incidents |
| [Musique](https://nova.ezagroup.fr/musique) | Ce qui s'écoute en ce moment, avec des membres anonymes par défaut |
| [Tendances](https://nova.ezagroup.fr/tendances) | L'utilisation de Nova |
| [Version](https://nova.ezagroup.fr/version) | La Nova en ligne et ses derniers changements |
| [Équipe](https://nova.ezagroup.fr/equipe) | Qui fait Nova |

Ce qui est gardé, combien de temps et chez qui : [politique de confidentialité](https://nova.ezagroup.fr/confidentialite).

---

<div align="center">

[← Les coins](economie.md) · [Tout le dossier](README.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
