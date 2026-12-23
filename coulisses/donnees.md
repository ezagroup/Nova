<img src="../images/entetes/coulisses-donnees.png" alt="Les données et les sauvegardes" width="100%">

# Les données et les sauvegardes

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org) [![Neon](https://img.shields.io/badge/Neon-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0ibTYgMTQgMS41LTIuOUEyIDIgMCAwIDEgOS4yNCAxMEgyMGEyIDIgMCAwIDEgMS45NCAyLjVsLTEuNTQgNmEyIDIgMCAwIDEtMS45NSAxLjVINGEyIDIgMCAwIDEtMi0yVjVhMiAyIDAgMCAxIDItMmgzLjlhMiAyIDAgMCAxIDEuNjkuOWwuODEgMS4yYTIgMiAwIDAgMCAxLjY3LjlIMThhMiAyIDAgMCAxIDIgMnYyIi8%2BPC9zdmc%2B)](https://neon.tech) ![Jamais vendues](https://img.shields.io/badge/Jamais_vendues-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTIwIDEzYzAgNS0zLjUgNy41LTcuNjYgOC45NWExIDEgMCAwIDEtLjY3LS4wMUM3LjUgMjAuNSA0IDE4IDQgMTNWNmExIDEgMCAwIDEgMS0xYzIgMCA0LjUtMS4yIDYuMjQtMi43MmExLjE3IDEuMTcgMCAwIDEgMS41MiAwQzE0LjUxIDMuODEgMTcgNSAxOSA1YTEgMSAwIDAgMSAxIDF6Ii8%2BIDxwYXRoIGQ9Im05IDEyIDIgMiA0LTQiLz48L3N2Zz4%3D) [![Politique complète](https://img.shields.io/badge/Politique_compl%C3%A8te-3f7fe0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTE1IDJINmEyIDIgMCAwIDAtMiAydjE2YTIgMiAwIDAgMCAyIDJoMTJhMiAyIDAgMCAwIDItMlY3WiIvPiA8cGF0aCBkPSJNMTQgMnY0YTIgMiAwIDAgMCAyIDJoNCIvPiA8cGF0aCBkPSJNMTAgOUg4Ii8%2BIDxwYXRoIGQ9Ik0xNiAxM0g4Ii8%2BIDxwYXRoIGQ9Ik0xNiAxN0g4Ii8%2BPC9zdmc%2B)](https://nova.ezagroup.fr/confidentialite)

Tes réglages, tes coins et tes playlists doivent survivre à un redémarrage, à une panne et à une erreur. Voici comment.

## Une base séparée

```mermaid
flowchart LR
    N{{"Nova"}} <-->|"lit et écrit"| B[("Base<br/>PostgreSQL")]
    B --> S["Une copie<br/>chaque nuit"]
    B --> R["Retour en arrière<br/>jusqu'à 7 jours"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class N nova
    class B part
    class S,R ok
```

La base n'est pas dans Nova : elle est hébergée à part. **Redémarrer Nova n'y touche pas.** Un changement est enregistré en entier, ou pas du tout : jamais à moitié.

## Les sauvegardes

| Protection | Contre quoi |
|---|---|
| **Copie complète chaque nuit**, gardée 14 jours | Une grosse perte |
| **Retour à n'importe quel moment** des 7 derniers jours | Une fausse manipulation |
| **Restauration essayée pour de vrai** | Une sauvegarde qui ne marcherait pas |

Une sauvegarde jamais testée n'en est pas une. Celle de Nova a été restaurée sur une copie en décembre 2026, et toutes les tables étaient là. [L'audit](../audits/securite-2026-12/README.md#sauvegardes)

## Combien de temps ?

| Donnée | Durée |
|---|---|
| **Conversation avec l'IA** | 7 jours |
| **Voix dans un salon** | Pas gardée par Nova |
| **Alertes de sécurité d'un serveur** | 30 jours |
| **Activité pour les coins** (des minutes, jamais le contenu) | 35 jours |
| **Coins, réglages, tickets d'un serveur** | Tant que Nova y est, puis 30 jours |
| **Playlists et favoris** | Tant que tu utilises Nova |
| **Achats** | 10 ans, c'est une obligation comptable |
| **Numéro de carte bancaire** | Jamais : il va directement chez Stripe |

La liste complète et officielle est dans la [politique de confidentialité](https://nova.ezagroup.fr/confidentialite). En cas de différence, c'est elle qui compte.

## Si tu retires Nova de ton serveur

Rien n'est effacé tout de suite. Tu as **30 jours** pour changer d'avis et tout retrouver. Ensuite, les données du serveur sont supprimées automatiquement.

## Reprendre la main

| Tu veux | Fais ça |
|---|---|
| **Effacer la mémoire de l'IA** | `/ia` |
| **Supprimer ton profil** | `/profil` |
| **Rester anonyme sur la page Musique** | Rien à faire, c'est le réglage de départ |
| **Une copie ou une suppression complète** | Un ticket sur le [serveur support](https://discord.gg/rjuRmGbFrP) |

---

<div align="center">

[← La voix, de l'intérieur](voix.md) · [Tout le dossier](README.md) · [Les cartes et les boutons →](panneaux.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
