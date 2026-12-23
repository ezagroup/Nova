<img src="../images/entetes/statut-lire.png" alt="Lire la page de statut" width="100%">

# Lire la page de statut

[![Ouvrir la page](https://img.shields.io/badge/Ouvrir_la_page-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMTAiLz4gPHBhdGggZD0ibTkgMTIgMiAyIDQtNCIvPjwvc3ZnPg%3D%3D)](https://nova.ezagroup.fr/status) ![Mise à jour toute seule](https://img.shields.io/badge/Mise_%C3%A0_jour_toute_seule-3f7fe0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTMgMTJhOSA5IDAgMCAxIDktOSA5Ljc1IDkuNzUgMCAwIDEgNi43NCAyLjc0TDIxIDgiLz4gPHBhdGggZD0iTTIxIDN2NWgtNSIvPiA8cGF0aCBkPSJNMjEgMTJhOSA5IDAgMCAxLTkgOSA5Ljc1IDkuNzUgMCAwIDEtNi43NC0yLjc0TDMgMTYiLz4gPHBhdGggZD0iTTggMTZIM3Y1Ii8%2BPC9zdmc%2B)

[En haut](#en-haut--létat-général) · [Les quatre chiffres](#les-quatre-chiffres) · [Les couleurs](#les-couleurs) · [Les barres](#les-barres) · [Les groupes](#les-groupes)

## En haut : l'état général

Une phrase dit l'essentiel, et une pastille donne la couleur.

| Tu lis | Ça veut dire |
|---|---|
| **Tout fonctionne** | Aucun problème connu |
| **Certains services sont perturbés** | Nova marche, mais une partie peut avoir des ratés |
| **Panne en cours** | Une partie de Nova est indisponible, l'équipe travaille dessus |
| **Maintenance en cours** | C'est prévu : Nova est arrêtée volontairement |
| **Nova redémarre** | Une mise à jour vient d'arriver, attends quelques secondes |

## Les quatre chiffres

| Chiffre | Ce qu'il mesure | Dans l'idéal |
|---|---|---|
| **Connexion Discord** | L'aller-retour entre Nova et Discord | Quelques dizaines à une centaine de ms |
| **Réponse des commandes** | Le temps avant la première réponse à une commande | Le plus bas possible |
| **Base de données** | Le temps pour lire un réglage | Quelques ms |
| **Disponibilité** | La part du temps où le bot a fonctionné | 100 % |

> [!NOTE]
> **1 ms, c'est un millième de seconde.** Un clignement d'œil dure entre 100 et 400 ms.
>
> « En attente » veut dire que personne n'a encore tapé de commande depuis le dernier redémarrage. Ce n'est pas une panne.

## Les couleurs

| Couleur | Sens |
|---|---|
| **Vert** | Tout va bien |
| **Orange** | Perturbé ou dégradé : ça marche, moins bien que d'habitude |
| **Rouge** | En panne |
| **Bleu** | Maintenance prévue |
| **Gris** | Pas de mesure ce jour-là |

L'orange compte. Un serveur de musique qui cherche mal mais qui joue bien n'est **pas** en panne, et l'afficher en rouge serait faux. L'afficher en vert aussi.

## Les barres

Un trait par jour, aujourd'hui tout à droite. Passe la souris dessus : le jour et la durée du problème s'affichent.

<img src="../images/captures/statut-services.png" alt="Les barres de chaque service" width="100%">

Quand il y a peu de jours à montrer, la barre est une ligne fine. Elle se découpe en traits au fil du temps.

## Les groupes

| Groupe | Qui le mesure |
|---|---|
| **Bot et fonctions** : bot, musique, radio, IA, modération, sécurité, rôles | Nova elle-même |
| **Bot, base de données et Discord** | Better Stack, de l'extérieur |
| **Serveurs de musique privés** : les trois serveurs de Nova | Better Stack, de l'extérieur |
| **Serveur de secours** : un serveur public, en dernier recours | Better Stack, de l'extérieur |

La ligne **Discord** vient de Discord. Si elle est orange, le problème est chez eux, et tous les bots le ressentent.

## Pour les curieux

Les mêmes données existent en version brute, pour les programmes : [nova.ezagroup.fr/api/status](https://nova.ezagroup.fr/api/status).

---

<div align="center">

[Tout le dossier](README.md) · [Les serveurs de musique →](serveurs-de-musique.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
