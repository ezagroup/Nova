<img src="../images/entetes/securite-paiements.png" alt="Les paiements" width="100%">

# Les paiements

![Carte jamais vue par Nova](https://img.shields.io/badge/Carte_jamais_vue_par_Nova-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3Qgd2lkdGg9IjIwIiBoZWlnaHQ9IjE0IiB4PSIyIiB5PSI1IiByeD0iMiIvPiA8cGF0aCBkPSJNMiAxMGgyMCIvPjwvc3ZnPg%3D%3D) ![Messages signés](https://img.shields.io/badge/Messages_sign%C3%A9s-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTIwIDEzYzAgNS0zLjUgNy41LTcuNjYgOC45NWExIDEgMCAwIDEtLjY3LS4wMUM3LjUgMjAuNSA0IDE4IDQgMTNWNmExIDEgMCAwIDEgMS0xYzIgMCA0LjUtMS4yIDYuMjQtMi43MmExLjE3IDEuMTcgMCAwIDEgMS41MiAwQzE0LjUxIDMuODEgMTcgNSAxOSA1YTEgMSAwIDAgMSAxIDF6Ii8%2BIDxwYXRoIGQ9Im05IDEyIDIgMiA0LTQiLz48L3N2Zz4%3D) ![Un seul remboursement](https://img.shields.io/badge/Un_seul_remboursement-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTMgMTJhOSA5IDAgMCAxIDktOSA5Ljc1IDkuNzUgMCAwIDEgNi43NCAyLjc0TDIxIDgiLz4gPHBhdGggZD0iTTIxIDN2NWgtNSIvPiA8cGF0aCBkPSJNMjEgMTJhOSA5IDAgMCAxLTkgOSA5Ljc1IDkuNzUgMCAwIDEtNi43NC0yLjc0TDMgMTYiLz4gPHBhdGggZD0iTTggMTZIM3Y1Ii8%2BPC9zdmc%2B) ![Stripe](https://img.shields.io/badge/Stripe-635bff?style=flat-square&logo=stripe&logoColor=white) [![Mon compte](https://img.shields.io/badge/Mon_compte-3f7fe0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTE5IDIxdi0yYTQgNCAwIDAgMC00LTRIOWE0IDQgMCAwIDAtNCA0djIiLz4gPGNpcmNsZSBjeD0iMTIiIGN5PSI3IiByPSI0Ii8%2BPC9zdmc%2B)](https://nova.ezagroup.fr/compte)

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
