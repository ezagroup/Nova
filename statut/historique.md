<img src="../images/entetes/statut-historique.png" alt="L'historique et les pourcentages" width="100%">

# L'historique et les pourcentages

![Remis à zéro le 23 décembre 2026](https://img.shields.io/badge/Remis_%C3%A0_z%C3%A9ro_le_23_d%C3%A9cembre_2026-3f7fe0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTMgMTJhOSA5IDAgMCAxIDktOSA5Ljc1IDkuNzUgMCAwIDEgNi43NCAyLjc0TDIxIDgiLz4gPHBhdGggZD0iTTIxIDN2NWgtNSIvPiA8cGF0aCBkPSJNMjEgMTJhOSA5IDAgMCAxLTkgOSA5Ljc1IDkuNzUgMCAwIDEtNi43NC0yLjc0TDMgMTYiLz4gPHBhdGggZD0iTTggMTZIM3Y1Ii8%2BPC9zdmc%2B) ![Rien n'est peint en vert](https://img.shields.io/badge/Rien_n%27est_peint_en_vert-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMTAiLz4gPHBhdGggZD0ibTkgMTIgMiAyIDQtNCIvPjwvc3ZnPg%3D%3D)

« 99,9 % de disponibilité », ça sonne bien. Voici ce que ça veut dire, et comment on le calcule.

## Ce que cache un pourcentage

| Disponibilité | Sur 30 jours, ça fait |
|---|---|
| **99 %** | 7 h 12 d'arrêt |
| **99,9 %** | 43 minutes |
| **99,99 %** | 4 minutes |
| **100 %** | Aucune coupure mesurée |

« Aucune coupure **mesurée** », et pas « aucune coupure » : un arrêt très court peut passer entre deux contrôles.

## Ce qui compte, et ce qui ne compte pas

| Situation | Compte comme une panne ? |
|---|---|
| Le service ne répond plus | Oui |
| Un incident majeur ou critique est ouvert | Oui, pour le service touché |
| Un incident mineur : des ratés, sans coupure | Non, mais le jour est orange |
| Une maintenance annoncée | Non |
| Un jour sans mesure | Il n'entre pas dans le calcul |

## La remise à zéro du 23 décembre 2026

Ce soir-là, l'historique des pages de statut est **reparti de zéro**, à 20 h. Nova venait d'être presque entièrement refaite et un troisième serveur de musique arrivait : l'ancien historique parlait d'une Nova qui n'existe plus.

Il y avait eu des pannes avant, et on ne le cache pas :

- **les barres commencent au 23 décembre**, elles ne montrent pas de faux jours verts avant ;
- **la date de la remise à zéro est écrite** sur les pages ;
- **la ligne Discord n'a pas bougé** : cet historique est celui de Discord ;
- **les grandes étapes restent racontées** dans [l'histoire de Nova](../projet/histoire.md), même les moins glorieuses.

## Jusqu'où remontent les barres

| Page | Au maximum |
|---|---|
| [Statut de Nova](https://nova.ezagroup.fr/status) | 30 jours |
| [Serveurs de musique](https://status-lavalink.ezagroup.org) | 90 jours, et les 48 derniers tests |

---

<div align="center">

[← Qui surveille Nova ?](surveillance.md) · [Tout le dossier](README.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
