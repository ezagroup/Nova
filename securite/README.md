<img src="../images/entetes/securite-dossier.png" alt="Comment Nova est sécurisée" width="100%">

# Comment Nova est sécurisée

**20 pages, une par sujet.** Chacune explique ce qui pourrait arriver, ce que fait Nova, et ce qu'elle ne peut pas faire. Pas besoin de savoir coder.

Pressé ? Lis [Protéger ton serveur](ton-serveur.md) : c'est une liste à cocher.

## La carte

```mermaid
flowchart LR
    M(["Membres"]) --> D["Droits vérifiés<br/>à chaque clic"]
    V(["Visiteurs<br/>du site"]) --> S["Connexion<br/>et formulaires"]
    D --> N{{"Nova"}}
    S --> N
    N --> B[("Données<br/>sauvegardées")]
    N --> I["IA sans<br/>droits en plus"]
    N --> P["Paiements<br/>chez Stripe"]
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class N nova
    class D,S,I,P part
    class B ok
```

## Cinq principes

1. **Vérifier au dernier moment.** Les droits sont relus au clic, pas à l'ouverture.
2. **Garder le moins possible.** Une donnée qu'on n'a pas ne peut pas fuiter.
3. **Prévenir avant de punir.** Dans le doute, une personne décide.
4. **Dire quand ça rate.** Une protection silencieuse donne une fausse confiance.
5. **Tester l'attaque, pas seulement la correction.** Et la refaire à chaque mise à jour.

## Sur ton serveur

| Page | En deux mots |
|---|---|
| [**Contre quoi Nova se protège**](menaces.md) | Les dangers réels, et la réponse à chacun |
| [**Pendant un raid**](raids.md) | Ce que fait Nova, seconde par seconde |
| [**Quand un admin est piraté**](compte-pirate.md) | L'anti-destruction surveille aussi ceux qui ont tous les droits |
| [**Les messages dangereux**](messages.md) | Spam, mentions, insultes : ce que Nova regarde |
| [**Les liens et les images**](liens-et-images.md) | Reconnaître un piège, et ne pas tomber dedans |
| [**Les faux comptes « Nova Support »**](faux-comptes.md) | Reconnaître quelqu'un qui se fait passer pour l'équipe |
| [**Protéger ton serveur**](ton-serveur.md) | Dix minutes, et une liste à cocher |

## Dans Nova

| Page | En deux mots |
|---|---|
| [**Les droits, vérifiés à chaque clic**](droits.md) | Qui peut faire quoi, et comment Nova s'en assure |
| [**Une IA qu'on ne peut pas retourner**](ia.md) | Ce qui l'empêche d'obéir à la mauvaise personne |
| [**Les tickets**](tickets.md) | Une conversation privée doit le rester |
| [**Les coins, sans triche**](coins.md) | Deux clics au même instant ne donnent rien de plus |
| [**Ce que l'équipe Nova peut faire**](equipe.md) | Et surtout, ce qu'elle ne peut pas faire sans toi |

## Le site, l'argent et les données

| Page | En deux mots |
|---|---|
| [**Le site**](site.md) | Ce qui protège chaque page de nova.ezagroup.fr |
| [**Se connecter au site**](connexion.md) | Sans mot de passe, et sans rien garder de trop |
| [**Les paiements**](paiements.md) | Ta carte, les prix et les remboursements |
| [**Les données**](donnees.md) | Ce qui est gardé, où, et qui peut le lire |

## Dans la durée

| Page | En deux mots |
|---|---|
| [**Mettre à jour sans rien casser**](mises-a-jour.md) | Une faille corrigée ne doit jamais revenir |
| [**Rester debout**](pannes.md) | La sécurité, c'est aussi être là |
| [**Si quelqu'un trouve une faille**](faille.md) | De ton message à la correction |
| [**Les limites, sans détour**](limites.md) | Ce qu'on ne dit pas, et ce qu'on ne sait pas |

## Les preuves

[L'audit de sécurité de décembre 2026](../audits/securite-2026-12/README.md) : 3 271 essais sur le bot, 246 sur le site, **21 failles trouvées et corrigées**, toutes publiées.

---

<div align="center">

[Accueil](../README.md) · [Les audits](../audits/README.md) · [Signaler une faille](../SECURITY.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
