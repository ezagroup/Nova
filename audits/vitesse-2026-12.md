<img src="../images/entete-audit-vitesse.png" alt="Audit de vitesse de Nova, décembre 2026" width="100%">

# Audit de vitesse, décembre 2026

**Nova commence à répondre à un clic en 1 ms, et tient 100 commandes par seconde sans ralentir.** Le reste de l'attente vient du trajet entre Discord et le serveur de Nova.

- **Le point fort :** les écrans les plus profonds répondent aussi vite que les premiers.
- **Le point faible :** la musique et l'IA dépendent de services extérieurs, qui peuvent traîner. Nova attendait trop longtemps avant de passer au suivant.
- **Ce qui a changé :** les panneaux s'ouvrent en un seul échange avec Discord, et un service lent est remplacé plus tôt.

| | |
|---|---|
| **Date** | 23 décembre 2026 |
| **Type** | Audit interne, avec accès complet au code |
| **Mené par** | EZA Group, avec l'aide de Claude, une IA d'Anthropic |
| **Environnement** | Copie locale de Nova, et mesures relevées en ligne dans les journaux |
| **Volume** | 263 essais de commandes, 766 clics, 7 943 commandes et 31 867 messages sous la charge, 6 040 pages du site |

[Télécharger en PDF](vitesse-2026-12.pdf)

Ce n'est pas un audit mené par un cabinet indépendant. La méthode, les résultats et les limites sont publiés pour que chacun puisse juger.

## Résultats en bref

<img src="../images/vitesse-parties.png" alt="Commandes et panneaux : 1 ms avant de répondre. Musique : 0,7 seconde. IA : 2,1 secondes. Base de données lente : Nova ne se bloque plus. Site : 10 ms par page. Charge : 100 commandes par seconde" width="100%">

## Méthode

1. **Relever les vrais temps.** Nova chronomètre chaque commande, chaque réponse de l'IA et chaque musique dans ses journaux.
2. **Rejouer sur une copie complète.** Le vrai code tourne sur une machine isolée, avec un faux Discord. Chaque échange y prend 150 ms, chaque requête à la base 2 ms.
3. **Imiter les pannes.** Base très lente, serveur de musique muet, modèle d'IA bloqué.
4. **Charger la copie** jusqu'à ce qu'elle ralentisse, avec la même puissance qu'en ligne : un demi-processeur et 512 Mo de mémoire.
5. **Corriger**, puis refaire la même mesure.

Deux chiffres reviennent dans ce document. La **valeur du milieu** : la moitié des essais sont plus rapides. Le **95 %** : seul un essai sur vingt est plus lent.

## Commandes et panneaux

<img src="../images/vitesse-trajet.png" alt="Une commande en ligne : 128 ms de Discord à Nova, 1 ms de travail, 448 ms pour l'aller et retour vers Discord" width="100%">

**Le travail de Nova est presque invisible.** En ligne, un aller et retour vers Discord prend de 268 à 448 ms, et Nova moins de 1 ms. Accélérer Nova revient donc à faire moins d'échanges.

C'est la correction principale : un panneau demandait deux échanges, il n'en demande plus qu'un.

<img src="../images/vitesse-panneaux.png" alt="En ligne, avant et après : configuration 1 339 puis 886 ms, équipe 930 puis 613, aide 767 puis 486, coins 721 puis 590" width="100%">

Sur ces quatre panneaux, l'attente a baissé d'environ 30 %. Les mesures ont été prises en ligne à 12h44, puis à 12h53. C'est une seule mesure par panneau : elle donne une tendance, pas une moyenne.

### Les écrans profonds

Les boutons et menus ont été ouverts un par un depuis chaque commande, jusqu'à six écrans de profondeur. 766 clics ont donné une réponse mesurable.

<img src="../images/vitesse-profondeur.png" alt="Réponse complète autour de 307 ms, du premier au sixième écran" width="100%">

| Mesure | Milieu | 95 % |
|---|---|---|
| Avant de répondre | Moins de 1 ms | 1 ms |
| Réponse complète | 307 ms | 524 ms |

- **Le plus long :** les installations automatiques, jusqu'à 5 secondes ou plus. Elles créent plusieurs salons, avec une pause entre chacun pour respecter les limites de Discord.
- **Aucun blocage :** le plus long arrêt de Nova pendant ces clics a duré 115 ms.

## Musique

<img src="../images/vitesse-musique.png" alt="23 lancements réels : 11 en moins de 0,5 seconde, 5 entre 0,5 et 1, 4 entre 1 et 3, 2 à 8,7 secondes, 1 à 32 secondes" width="100%">

Le temps va de la réception de la commande au début de la lecture. **La valeur du milieu est de 0,7 seconde.** Trois lancements ont été très lents, pour deux raisons :

- **Un lien Spotify refusé.** Les deux serveurs de musique le refusaient, et Nova en connectait un troisième, ce qui prenait 8 secondes. Elle cherche maintenant le titre par son nom.
- **Un salon vocal muet.** Un serveur ne rejoignait pas le salon, et Nova attendait 30 secondes. Elle attend maintenant 8 secondes, puis passe par l'autre serveur.

<img src="../images/vitesse-musique-panne.png" alt="Lien Spotify refusé : 7,8 secondes puis 1,3. Salon vocal muet : 52 secondes et un échec, puis 10,1 secondes et la musique démarre" width="100%">

Ces deux pannes ont été rejouées sur la copie, avec les temps relevés en ligne. En temps normal, rien ne change : 0,63 seconde pour un lien et 0,75 pour une recherche, avant comme après.

## Intelligence artificielle

<img src="../images/vitesse-ia.png" alt="99 réponses : 20 en moins de 1 seconde, 29 entre 1 et 2, 16 entre 2 et 3, 16 entre 3 et 5, 11 entre 5 et 8, 7 au-delà de 8 secondes" width="100%">

**La moitié des réponses arrive en 2,1 secondes ou moins.** Les plus longues ont deux causes : l'IA consulte plusieurs informations avant de répondre, ou le modèle de Google traîne.

<img src="../images/vitesse-ia-relais.png" alt="Avant, le premier modèle était attendu 15 secondes. Après, un second modèle est interrogé au bout de 4 secondes et le premier prêt répond" width="100%">

| Situation rejouée | Avant | Après |
|---|---|---|
| Journée normale, 95 % des réponses | 16,3 s | 5,3 s |
| Premier modèle bloqué, milieu | 16,2 s | 1,5 s |
| Premier modèle bloqué, réponse la plus longue | 18,1 s | 7,1 s |
| Premier modèle en erreur, milieu | 1,3 s | 1,3 s |

Dans la « journée normale », le premier modèle reste bloqué une fois sur seize, un peu comme dans les journaux.

## Base de données lente

Chaque requête a été ralentie à 300 ms, contre 2 ms en ligne. Une base lente ne doit ralentir que la personne qui attend, pas tous les serveurs en même temps.

<img src="../images/vitesse-base.png" alt="Nova se bloquait dans 124 essais sur 185, puis dans aucun" width="100%">

Environ 300 lectures et écritures ont été sorties de la boucle principale du bot.

## Forte charge

La copie a reçu en même temps des commandes, des messages et des questions à l'IA, de plus en plus vite, par paliers de 15 secondes.

<img src="../images/vitesse-charge.png" alt="95 % des commandes : 44 ms à 5 par seconde, 52 ms à 100 par seconde, 3,6 secondes à 150 et 13,6 secondes à 200" width="100%">

| Charge | Processeur | Mémoire | Commandes sans réponse |
|---|---|---|---|
| 5 commandes, 25 messages par seconde | 11 % | 156 Mo | 0 |
| 50 commandes, 200 messages | 54 % | 184 Mo | 0 |
| 100 commandes, 400 messages | 84 % | 219 Mo | 0 |
| 200 commandes, 800 messages | 100 % | 353 Mo | 0, mais trop tard pour Discord |

- **La limite est entre 100 et 150 commandes par seconde.** Au-delà, le processeur est plein et les réponses prennent du retard. Discord refuse une réponse après 3 secondes.
- **Nova ne plante pas.** Aucune erreur, aucune commande perdue, et elle reprend seule quand la charge retombe.
- **En ligne, il reste de la marge :** le processeur a tourné à 1,2 % en moyenne sur 12 heures, avec un maximum de 24 %.

Le site a reçu 10 pages différentes, jusqu'à 120 par seconde : 10 ms pour la valeur du milieu, 20 ms pour 95 % des pages, sans erreur.

## Démarrage

Une mise à jour redémarre Nova. Ses 25 serveurs sont chargés en 0,1 seconde, puis elle attend la liste des membres pendant 11,5 secondes. Les 11 salons où la musique joue en continu sont repris en 26 secondes environ.

## Ce qui a été corrigé

| N° | Partie | Problème | Correction |
|---|---|---|---|
| 1 | Panneaux | Deux échanges avec Discord pour ouvrir un panneau | Un seul échange |
| 2 | Panneaux | Des vérifications relues dans la base à chaque clic | Gardées en mémoire un court instant |
| 3 | Musique | Les suggestions attendaient YouTube jusqu'à 2,5 secondes | Elles s'affichent sans l'attendre |
| 4 | Musique | Un serveur lent retardait la recherche | L'autre serveur est interrogé en même temps |
| 5 | Musique | Un lien Spotify refusé prenait 8 secondes | Recherche par le titre |
| 6 | Musique | Un salon vocal muet prenait plus de 30 secondes | Second essai par l'autre serveur, après 8 secondes |
| 7 | IA | Un modèle bloqué était attendu 15 secondes | Un second modèle est interrogé après 4 secondes |
| 8 | Base de données | Une base lente bloquait tout le bot | Lectures et écritures faites à part |

## Limites

- **Copie locale :** elle ne reproduit ni les limites de Discord, ni les pannes de réseau. En ligne, la limite réelle peut être plus basse.
- **Un seul serveur Discord** dans les essais de charge, avec un nouveau membre à chaque commande.
- **IA simulée sous la charge :** ses temps viennent des journaux, ses réponses sont fausses. Les quotas des fournisseurs ne sont pas testés.
- **Musique et IA après correction :** les gains sont mesurés sur la copie, pas encore en ligne.
- **Services extérieurs :** la recherche YouTube, Spotify et les modèles d'IA peuvent ralentir à tout moment.
- **Durée :** ce document décrit Nova au 23 décembre 2026.

---

<div align="center">

[Accueil](../README.md) · [Audit de sécurité](securite-2026-12.md) · [Les technologies](../coulisses/README.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

<img src="../images/pied.png" alt="Un service EZA Group, créé par Harven" width="100%">

</div>
