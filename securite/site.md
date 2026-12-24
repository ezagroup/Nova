<img src="../images/entetes/securite-site.png" alt="Le site" width="100%">

# Le site

Le site contient de la documentation, mais aussi un espace client. Toutes les pages reçoivent la même protection, sans exception à retenir.

## Les consignes données au navigateur

| Consigne | Ce qu'elle empêche |
|---|---|
| **Toujours en HTTPS** | Lire ou modifier la page en route, sur un wifi public par exemple |
| **Pas d'affichage dans un cadre** | Cacher Nova sous une fausse page pour te faire cliquer |
| **Pas de vieux objets intégrés** | Charger un contenu dangereux d'un autre temps |
| **Type de fichier imposé** | Faire passer un fichier pour un autre |
| **Caméra, micro et position refusés** | Une page de Nova n'en a jamais besoin |
| **Adresse complète jamais transmise** | Un autre site ne sait pas quelle page tu regardais |

## Les formulaires

Chaque envoi important porte un jeton que seul ton navigateur peut fournir. Un autre site ne peut donc pas envoyer un formulaire à ta place pendant que tu es connecté. Ce jeton est comparé d'une façon qui ne laisse aucun indice à celui qui essaierait de le deviner.

## Les textes des membres

Un avis, une suggestion, un nom de serveur : tout est nettoyé avant d'être affiché. La mise en forme Discord marche, le code non. L'audit a essayé du code piégé dans les noms, les avis et les profils, sur 121 pages : rien ne s'est exécuté.

## Trop de demandes

Un visiteur qui insiste reçoit « ralentis » au lieu d'occuper le site. Le compte est gardé quelques instants en mémoire, jamais enregistré. Devant le domaine, Cloudflare filtre les robots connus.

## Si le bot est débordé

Le site tourne à part, dans le même programme : il répond même quand le bot est occupé.

---

<div align="center">

[← Les faux comptes « Nova Support »](faux-comptes.md) · [Tout le dossier](README.md) · [Se connecter au site →](connexion.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
