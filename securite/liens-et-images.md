<img src="../images/entetes/securite-liens-et-images.png" alt="Les liens et les images" width="100%">

# Les liens et les images

Un lien peut piéger deux victimes : toi, et Nova elle-même.

## Les liens qui visent tes membres

Nova compare l'adresse **réelle** avec ce qu'elle prétend être.

| Le piège | Ce que Nova regarde |
|---|---|
| Une adresse presque identique à celle de Discord, Steam ou Roblox | La ressemblance avec le vrai site |
| Des lettres d'un autre alphabet, qui se ressemblent | L'adresse est ramenée à des lettres simples avant d'être lue |
| Un texte qui affiche une adresse et mène à une autre | Les deux sont comparées |
| Une adresse coupée avec des espaces ou « point » | Elle est recollée avant d'être lue |
| Un fichier qui lance un programme | Son type |

Un site n'est considéré comme une arnaque que s'il **imite une marque**. Un petit site inconnu n'est pas puni parce qu'il est inconnu.

## Les liens qui visent Nova

Certaines fonctions téléchargent une image donnée par un membre, pour un message de bienvenue par exemple. Quelqu'un pourrait donner l'adresse d'une machine privée, pour faire lire à Nova ce qu'il ne peut pas voir lui-même.

```mermaid
flowchart LR
    A(["Lien donné<br/>par un membre"]) --> B{{"Où mène-t-il<br/>vraiment ?"}}
    B -->|"Machine privée"| X["Refusé"]
    B -->|"Site public"| C["Taille et type<br/>vérifiés"]
    C -->|"Trop gros, ou<br/>pas une image"| X
    C --> D(["Image ouverte"])
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class B nova
    class C part
    class D ok
    class X stop
```

- L'adresse est vérifiée **au moment même de la connexion**, et encore à chaque redirection.
- Le téléchargement s'arrête dès que le fichier dépasse la taille permise.
- Les dimensions de l'image sont lues **avant** de l'ouvrir : une image géante ne peut pas remplir la mémoire.

## Vérifier un lien toi-même

`/verifier` te dit si un lien ou une invitation est vraiment de Nova. L'adresse est seulement lue, jamais ouverte.

---

<div align="center">

[← Les messages dangereux](messages.md) · [Tout le dossier](README.md) · [Les faux comptes « Nova Support » →](faux-comptes.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
