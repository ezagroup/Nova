<img src="../images/entetes/securite-donnees.png" alt="Les données" width="100%">

# Les données

La donnée la mieux protégée est celle qu'on n'a pas. Nova commence par ne pas demander.

## Ce qu'elle ne garde pas

- Ton mot de passe Discord et ton numéro de carte : elle ne les voit jamais.
- La clé que Discord donne à la connexion : oubliée aussitôt.
- Ce qui est dit en vocal : la voix n'est pas conservée par Nova.
- Le contenu des messages, pour compter l'activité : seulement un nombre de minutes.

## Où est le reste

Dans une base PostgreSQL hébergée à part, en liaison chiffrée. Elle n'a aucun accès public. Un changement y est enregistré en entier, ou pas du tout.

## Les sauvegardes

| Protection | Contre quoi |
|---|---|
| Une copie complète chaque nuit, gardée 14 jours | Une grosse perte |
| Un retour en arrière dans les 7 derniers jours | Une fausse manipulation |
| Une restauration essayée pour de vrai | Une sauvegarde qui ne marcherait pas |

## Effacer sans se tromper

- **Nova quitte un serveur** : ses données sont supprimées 30 jours plus tard. Le délai permet de revenir sans rien perdre.
- **Un serveur où Nova est encore n'est jamais touché.**
- Certaines lignes doivent rester : les achats (la loi), la preuve d'acceptation des conditions, et la sécurité.

## Tes droits

Tu peux demander à voir tes données, à en recevoir une copie ou à les supprimer, avec un ticket sur le [serveur support](https://discord.gg/rjuRmGbFrP). La liste officielle est dans la [politique de confidentialité](https://nova.ezagroup.fr/confidentialite). En cas de différence, c'est elle qui compte.

[Le détail, donnée par donnée](../coulisses/donnees.md)

---

<div align="center">

[← Une IA qu'on ne peut pas retourner](ia.md) · [Tout le dossier](README.md) · [Les coins, sans triche →](coins.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
