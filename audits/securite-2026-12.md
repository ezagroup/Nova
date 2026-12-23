<img src="../images/entete-audit-securite.png" alt="Audit de sécurité de Nova, décembre 2026" width="100%">

# Audit de sécurité, décembre 2026

**21 failles trouvées, 21 corrigées et en ligne.** Trois étaient graves. L'audit couvre le bot, le site, les paiements, l'IA, la base de données et les sauvegardes.

- **Le point faible :** des droits mal vérifiés, dans près de la moitié des cas.
- **Le point fort :** les paiements, les coins et la base de données ont résisté à toutes les attaques.
- **Ce qui a changé :** les droits sont vérifiés à l'ouverture d'un panneau, puis à chaque clic, et des tests automatiques surveillent les failles principales.

| | |
|---|---|
| **Date** | 23 décembre 2026 |
| **Type** | Audit interne, avec accès complet au code |
| **Mené par** | EZA Group, avec l'aide de Claude, une IA d'Anthropic |
| **Environnement** | Copie locale de Nova. Aucun serveur, membre ou paiement réel touché |
| **Volume** | 3 271 essais sur le bot, 246 sur les adresses du site, 913 tests automatiques |

[Télécharger en PDF](securite-2026-12.pdf)

Ce n'est pas un audit mené par un cabinet indépendant. La méthode, les résultats et les limites sont publiés pour que chacun puisse juger.

## Nova en bref

Nova est un bot Discord en français, avec son site. Le bot et le site forment un seul programme, entouré de services spécialisés.

<img src="../images/audit-perimetre.png" alt="Carte de Nova : les membres, le bot et le site, puis les données, la musique, l'IA et les paiements, avec le résultat de chaque contrôle" width="100%">

| Partie | Contenu | Ce qui a été contrôlé |
| --- | --- | --- |
| Bot | 87 commandes, plus de 110 000 lignes de Python | Droits, panneaux, commandes internes, liens, images |
| Site | nova.ezagroup.fr, 98 adresses contrôlées | Connexion, espace client, formulaires, pages publiques |
| Musique | Deux serveurs Lavalink | Mot de passe, droits du programme |
| IA | Google Gemini, Groq en secours | Outils que l'IA peut lancer, limites par personne |
| Données | PostgreSQL, 178 tables | Accès publics, stockage des connexions, sauvegardes |
| Paiements | Stripe | Prix, reçus, confirmations, abonnements |

## Méthode

1. **Lecture du code :** droits, liens sortants, paiements, clés, dépendances et historique des versions.
2. **Attaque d'une copie complète**, avec plusieurs profils : personne sans compte, simple membre, modérateur, administrateur d'un autre serveur, et personne qui vient de perdre ses droits.
3. **Correction**, puis nouvel essai de la même attaque.
4. **Tests automatiques** sur les failles principales, pour éviter qu'elles reviennent.

<img src="../images/audit-essais.png" alt="Nombre d'essais : panneaux et boutons 3 105, tests automatiques 913, pages piégées ouvertes 363, coins 264, adresses du site 246, outils de l'IA 143, commandes sans droits 88, tickets et modération 78" width="100%">

### Déroulé

<img src="../images/audit-deroule.png" alt="Déroulé du 23 décembre 2026, de 13h48 à 15h22 : 11 corrections, puis 8, puis 2" width="100%">

## Résultats

<img src="../images/audit-gravite.png" alt="Bot Discord : 3 graves, 5 moyennes, 7 faibles. Site : 2 moyennes, 3 faibles. Dépendances : 1 moyenne" width="100%">

**Près de la moitié des failles viennent de droits mal vérifiés.** C'est donc la partie la plus testée : 1 477 boutons, menus et fenêtres ont été parcourus, jusqu'à six écrans de profondeur.

<img src="../images/audit-causes.png" alt="Causes : droits mal vérifiés 10, limites absentes 4, liens et redirections 2, informations devinables 2, exécution de code 1, actions simultanées 1, bibliothèque dépassée 1" width="100%">

| Gravité | Définition |
|---|---|
| Grave | Donne des droits importants, ou peut toucher beaucoup de serveurs |
| Moyenne | Demande des conditions particulières, ou a un effet limité |
| Faible | Abus mineur, ou risque surtout théorique |

### Les 21 failles et leur correction

La colonne « Type » suit le [classement CWE](https://cwe.mitre.org/). Sous chaque faille, ce qui a été corrigé.

| N° | Gravité | Partie | Faille | Type |
|---|---|---|---|---|
| 1 | **Grave** | Bot | Un membre pouvait lever la sanction de quelqu'un d'autre<br><sub>Droits vérifiés à l'ouverture et à chaque clic</sub> | CWE-862 |
| 2 | **Grave** | Bot | Des commandes internes exécutaient du code, protégées par un seul contrôle<br><sub>Outils désactivés sur la version en ligne</sub> | CWE-749 |
| 3 | **Grave** | Bot | Des commandes internes agissaient sur tous les serveurs, sans l'accord du propriétaire<br><sub>14 commandes désactivées, 10 limitées aux serveurs de l'équipe</sub> | CWE-250 |
| 4 | Moyenne | Bot | Les avertissements groupés ne vérifiaient pas les droits<br><sub>Les droits sont vérifiés avant d'avertir</sub> | CWE-862 |
| 5 | Moyenne | Bot | Une image géante pouvait remplir la mémoire<br><sub>La taille est lue avant l'ouverture, une image trop grande est refusée</sub> | CWE-770 |
| 6 | Moyenne | Bot | Des liens étaient ouverts sans vérifier leur destination<br><sub>La destination est vérifiée, une machine privée est refusée</sub> | CWE-918 |
| 7 | Moyenne | Bot | Les demandes de support vocal pouvaient être traitées par n'importe quel membre<br><sub>Réservé au rôle support choisi par les administrateurs, ou à la permission Discord</sub> | CWE-862 |
| 8 | Moyenne | Bot | Les rôles automatiques pouvaient donner un rôle avec des pouvoirs<br><sub>Un rôle avec des pouvoirs n'est plus jamais donné seul</sub> | CWE-269 |
| 9 | Moyenne | Site | La connexion pouvait renvoyer vers un autre site<br><sub>Le retour reste toujours sur le site de Nova</sub> | CWE-601 |
| 10 | Moyenne | Site | Il manquait des limites de demandes et des protections du navigateur<br><sub>Limites par visiteur, et protections ajoutées sur toutes les pages</sub> | CWE-770, CWE-1021 |
| 11 | Moyenne | Dépendances | La bibliothèque d'images avait des failles connues<br><sub>Bibliothèque mise à jour</sub> | CWE-1395 |
| 12 | Faible | Bot | La couleur de Nova pouvait être changée sans droits, sur un serveur Premium<br><sub>Demande la permission de gérer le serveur</sub> | CWE-862 |
| 13 | Faible | Bot | Des panneaux restés ouverts marchaient encore après une perte de droits<br><sub>Les droits sont vérifiés de nouveau au clic</sub> | CWE-863 |
| 14 | Faible | Bot | Deux messages simultanés contournaient le délai de l'IA<br><sub>Un seul message passe à la fois, le suivant attend</sub> | CWE-362 |
| 15 | Faible | Bot | Les signalements de publicité n'avaient pas de limite<br><sub>Un signalement par jour et par serveur, pour chaque membre</sub> | CWE-770 |
| 16 | Faible | Bot | Un membre de l'équipe sans ce droit pouvait masquer un avis<br><sub>Le droit précis est demandé avant de masquer</sub> | CWE-863 |
| 17 | Faible | Bot | Gérer un seul salon suffisait pour en verrouiller un autre<br><sub>Les droits sont vérifiés dans le salon visé</sub> | CWE-863 |
| 18 | Faible | Bot | Un modérateur pouvait avertir quelqu'un de plus haut placé<br><sub>La hiérarchie des rôles est respectée</sub> | CWE-863 |
| 19 | Faible | Site | Les signalements n'avaient pas de limite<br><sub>Limite par personne</sub> | CWE-770 |
| 20 | Faible | Site | La durée de comparaison du secret des votes donnait des indices<br><sub>Comparaison en temps constant</sub> | CWE-208 |
| 21 | Faible | Site | La page des écoutes permettait de retrouver un serveur<br><sub>Les identifiants changent à chaque démarrage et ne mènent plus à un serveur</sub> | CWE-200 |

## Les trois failles graves

### 1. Lever la sanction de quelqu'un d'autre

<img src="../images/audit-sanction.png" alt="Avant, Nova ne vérifiait rien et la sanction était levée. Après, Nova vérifie les droits à l'ouverture et à chaque clic" width="100%">

- **Cause :** la permission était déclarée sur une sous-commande. Discord n'applique pas ces permissions sur une sous-commande, donc la déclaration n'avait aucun effet.
- **Correction :** Nova vérifie elle-même les droits, à l'ouverture du panneau puis à chaque clic. Lever un bannissement demande le droit de bannir.
- **Prévention :** un test automatique échoue si une sous-commande compte seulement sur Discord pour ses droits.
- **Exploitation :** les journaux, disponibles depuis fin octobre, montrent une seule utilisation de la commande, le 23 novembre. Rien ne permet de dire si elle était légitime.

### 2. Exécution de code par des commandes internes

- **Cause :** des outils de développement étaient restés actifs. Le compte Discord du créateur était leur seule protection.
- **Correction :** ils sont désactivés sur la version en ligne. Un compte Discord volé ne suffit plus.

### 3. Commandes internes trop puissantes

- **Cause :** 24 commandes réservées au créateur marchaient sur tous les serveurs. Certaines pouvaient bannir ou supprimer en masse.
- **Correction :** 14 sont désactivées sur la version en ligne. Les 10 autres ne marchent plus que sur les serveurs de l'équipe Nova.

## D'autres corrections en détail

### Les liens et les images

Nova ouvre des liens donnés par les membres, pour une image de bienvenue par exemple. Un lien pouvait la faire parler à une machine privée de l'hébergeur, et une image géante pouvait remplir sa mémoire. Chaque lien passe maintenant par le même contrôle.

<img src="../images/audit-liens.png" alt="Lien reçu, destination vérifiée, taille vérifiée, puis ouverture" width="100%">

### Les rôles donnés automatiquement

Le règlement et l'arrivée d'un membre peuvent donner un rôle. Nova refuse maintenant de donner seule un rôle qui a des pouvoirs, comme gérer le serveur ou bannir.

### Les panneaux restés ouverts

Un panneau ouvert gardait les droits de la personne au moment de l'ouverture. Nova les vérifie de nouveau au clic : une personne qui perd son rôle perd ses accès aussitôt.

## Le site

Le bot a son propre site : documentation, annuaire, espace client et abonnements. Ses 98 adresses ont reçu 246 attaques, avec un inconnu, un faux jeton, un cookie inventé et des paramètres piégés.

<img src="../images/site-nouveaute.png" alt="Le site de Nova, page d'une nouveauté" width="100%">

| Protection | Rôle |
| --- | --- |
| HTTPS obligatoire (HSTS) | Personne ne lit la connexion en route |
| Affichage dans un cadre refusé | Un autre site ne peut pas cacher Nova sous une fausse page |
| Jetons CSRF sur les formulaires | Un autre site ne peut pas agir à la place d'une personne connectée |
| Limites de demandes | Un robot est ralenti avant d'occuper le site |
| Redirections contrôlées | Après la connexion, on reste toujours sur le site |
| Connexions stockées hachées | Une copie de la base ne permet pas de se connecter |
| Cloudflare devant le site | Les robots connus sont filtrés |

## Ce qui a résisté

| Partie | Essais | Résultat |
|---|---|---|
| Paiements | Reçus d'autres clients, prix modifiés, fausses confirmations | Tout refusé |
| Coins | 11 actions, 24 clics simultanés chacune | Aucun coin en trop |
| Outils de l'IA | 143 appels, comme si l'IA était totalement manipulée | Aucun droit en plus pour un membre |
| Tickets | Lecture, fermeture et suppression par un inconnu ou un autre serveur | Tout refusé |
| Site | Code malveillant dans les noms, avis et profils, sur 121 pages | Aucun code exécuté |
| Base de données | Accès publics et stockage des connexions | Aucun accès public, connexions stockées hachées |

## Sauvegardes

<img src="../images/audit-sauvegardes.png" alt="Retour en arrière possible : 6 heures avant, 7 jours depuis le 23 décembre" width="100%">

| | Avant | Depuis le 23 décembre |
|---|---|---|
| Retour en arrière | 6 heures | 7 jours, complet le 30 décembre |
| Copie complète | Aucune automatique | Chaque nuit, gardée 14 jours |
| Restauration | Jamais testée | Testée sur une copie, 178 tables retrouvées |

## Limites

- **Audit interne :** un regard extérieur pourrait trouver autre chose.
- **IA :** ses outils ont été vérifiés, pas ses réponses. Elle peut toujours se tromper.
- **Dépendances :** certaines ont des failles connues qui ne peuvent pas encore être corrigées. Elles sont suivies.
- **Hors périmètre :** Discord, l'hébergeur, le fournisseur de la base de données et Stripe.
- **Durée :** ce document décrit Nova au 23 décembre 2026. Un audit réduit les risques, il ne garantit pas l'absence de faille.

## Signaler une faille

La marche à suivre est dans [SECURITY.md](../SECURITY.md). Merci de ne pas ouvrir de signalement public.

---

<div align="center">

[Accueil](../README.md) · [Audit de vitesse](vitesse-2026-12.md) · [La sécurité, vue de l'intérieur](../coulisses/securite.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

<img src="../images/pied.png" alt="Un service EZA Group, créé par Harven" width="100%">

</div>
