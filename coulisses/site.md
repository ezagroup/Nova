<img src="../images/entetes/coulisses-site.png" alt="Le site et les paiements" width="100%">

# Le site et les paiements

![HTML](https://img.shields.io/badge/HTML-e34f26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-b59b00?style=flat-square&logo=javascript&logoColor=white) ![GSAP](https://img.shields.io/badge/GSAP-0a8a3a?style=flat-square&logo=greensock&logoColor=white) ![Connexion Discord](https://img.shields.io/badge/Connexion_Discord-5865f2?style=flat-square&logo=discord&logoColor=white) ![Stripe](https://img.shields.io/badge/Stripe-635bff?style=flat-square&logo=stripe&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-f38020?style=flat-square&logo=cloudflare&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white)

[nova.ezagroup.fr](https://nova.ezagroup.fr) n'est pas un site à part : c'est Nova elle-même qui l'affiche. Un réglage changé dans Discord se voit donc tout de suite sur le site.

## Avant d'arriver sur Nova

```mermaid
flowchart TB
    A(["Toi"]) --> B{{"Cloudflare"}}
    B -->|normal| C["Nova affiche<br/>la page"]
    B -->|robot connu| D["Arrêté"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class B nova
    class C ok
    class D stop
```

Le site passe par Cloudflare, qui filtre les robots connus et les attaques. Nova ajoute ses propres protections : HTTPS obligatoire, limites de demandes, formulaires protégés. Le détail et les essais : [l'audit de sécurité](../audits/securite-2026-12/README.md#le-site).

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
