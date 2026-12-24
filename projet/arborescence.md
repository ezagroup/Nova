<img src="../images/entetes/arborescence.png" alt="L'arborescence" width="100%">

# L'arborescence

![10 grandes parties](https://img.shields.io/badge/10_grandes_parties-c98a12?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0ibTYgMTQgMS41LTIuOUEyIDIgMCAwIDEgOS4yNCAxMEgyMGEyIDIgMCAwIDEgMS45NCAyLjVsLTEuNTQgNmEyIDIgMCAwIDEtMS45NSAxLjVINGEyIDIgMCAwIDEtMi0yVjVhMiAyIDAgMCAxIDItMmgzLjlhMiAyIDAgMCAxIDEuNjkuOWwuODEgMS4yYTIgMiAwIDAgMCAxLjY3LjlIMThhMiAyIDAgMCAxIDIgMnYyIi8%2BPC9zdmc%2B) ![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white) ![Code privé](https://img.shields.io/badge/Code_priv%C3%A9-c0392b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3Qgd2lkdGg9IjE4IiBoZWlnaHQ9IjExIiB4PSIzIiB5PSIxMSIgcng9IjIiIHJ5PSIyIi8%2BIDxwYXRoIGQ9Ik03IDExVjdhNSA1IDAgMCAxIDEwIDB2NCIvPjwvc3ZnPg%3D%3D)

De quoi Nova est faite. Les noms sont simplifiés, et le code n'est pas ici, mais le découpage est le vrai.

```text
Nova
├── Cœur
│   ├── Démarrage et commandes
│   ├── Une seule Nova active à la fois
│   ├── Reprise après un redémarrage
│   ├── Chronomètre de chaque commande
│   └── Règles d'accès : qui a le droit de faire quoi
│
├── Musique
│   ├── Recherche et suggestions
│   ├── File d'attente et lecteur
│   ├── Trois serveurs de musique, avec relais en cas de panne
│   ├── Autoplay
│   ├── Playlists et favoris
│   ├── Paroles qui suivent la chanson
│   ├── Radios
│   └── Filtres audio
│
├── Intelligence artificielle
│   ├── Conversation, seul ou à plusieurs
│   ├── Outils : ce qu'elle sait faire
│   ├── Mémoire et réglages
│   ├── Modération
│   ├── Images et fichiers
│   └── Voix : écouter et répondre
│
├── Sécurité
│   ├── Neuf protections
│   ├── Journal d'audit en direct
│   ├── Mode raid et cahier de l'attaque
│   ├── Équipe anti-raid
│   ├── Logs
│   └── Sanctions
│
├── Tickets
│   ├── Panneau, formulaires et suivi
│   ├── Assistant IA
│   ├── Transcriptions en ligne
│   └── Support vocal
│
├── Vie du serveur
│   ├── Bienvenue et départs
│   ├── Messages programmés
│   ├── Coins, missions, boutique et cagnottes
│   ├── Profils et badges
│   └── Bump, réseau et votes
│
├── Site
│   ├── Accueil, documentation et nouveautés
│   ├── Statut, musique en direct et tendances
│   ├── Annuaire des serveurs
│   ├── Mon compte, abonnement et reçus
│   ├── Idées et avis
│   ├── Pages légales
│   └── Protections, derrière Cloudflare
│
├── Paiements
│   ├── Premium et Premium Perso
│   ├── Crédits IA, dons et codes promo
│   └── Reçus et remboursements
│
├── Équipe Nova
│   ├── Grades, droits et journal
│   ├── Signalements, urgences et incidents
│   └── Annonces
│
└── Vérifications automatiques
```

## Où sont rangées les choses, ici

```text
ezagroup/Nova (ce dépôt)
├── README.md         La présentation, en français
├── README.en.md      The introduction, in English
├── CHANGELOG.md      Les grandes mises à jour
├── guides/           Apprendre à utiliser Nova
├── coulisses/        Comprendre comment elle marche
├── securite/         Comment Nova est protégée, sujet par sujet
├── beta/             Essayer les nouveautés avant tout le monde
├── audits/           Ce qui a été testé, trouvé et corrigé
│   ├── securite-2026-12/   Le rapport, ses images et son PDF
│   └── vitesse-2026-12/    Le rapport, ses images et son PDF
├── projet/           Sa taille, son histoire, la suite
├── images/
│   ├── captures/     Les écrans de Nova
│   ├── cartes/       Les vignettes de l'accueil
│   ├── entetes/      Le haut de chaque page
│   └── icones/       Les icônes des fonctions
└── marque/           Le logo et les badges
```

---

<div align="center">

[← Nova en chiffres](en-chiffres.md) · [Tout le dossier](README.md) · [Les technologies →](technologies.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
