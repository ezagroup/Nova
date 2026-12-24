<img src="../images/entetes/securite-paiements.png" alt="Les paiements" width="100%">

# Les paiements

**Nova ne voit jamais ton numéro de carte.** Il part directement chez Stripe, une entreprise spécialisée dans les paiements.

```mermaid
flowchart LR
    A(["Ta carte"]) --> B["Formulaire<br/>de Stripe"]
    B --> C["Stripe encaisse"]
    C -->|"Message signé"| D{{"Nova vérifie<br/>la signature"}}
    D --> E(["Achat livré"])
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class D nova
    class B,C part
    class E ok
```

## Les attaques prévues

| Tentative | Pourquoi elle échoue |
|---|---|
| **Changer le prix dans la page** | Le prix est décidé par le serveur, pas par le navigateur |
| **Envoyer un faux « c'est payé »** | Chaque message de Stripe porte une signature. Sans elle, il est ignoré |
| **Cliquer deux fois** | Un remboursement porte un numéro unique : répété, il ne part qu'une fois |
| **Ouvrir le reçu d'un autre** | Le reçu n'est montré qu'à la personne qui a payé |

L'audit a essayé des prix modifiés, de fausses confirmations et les reçus d'autres clients. Tout a été refusé.

## Les remboursements

Une demande est lue par une personne de l'équipe qui a ce droit précis. Le remboursement est fait par Stripe, vers le moyen de paiement d'origine.

## Ce que Nova garde

Le produit, le montant, le serveur et les numéros de référence de Stripe. La loi demande de garder ces lignes 10 ans.

## Reconnaître un vrai paiement

Un achat se fait sur `nova.ezagroup.fr`. Personne de l'équipe ne te demandera de payer par message, par carte cadeau ou par virement.

---

<div align="center">

[← Se connecter au site](connexion.md) · [Tout le dossier](README.md) · [Une IA qu'on ne peut pas retourner →](ia.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
