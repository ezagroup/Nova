<img src="../images/entetes/securite-ia.png" alt="Une IA qu'on ne peut pas retourner" width="100%">

# Une IA qu'on ne peut pas retourner

Une IA peut se laisser convaincre par un texte bien tourné. Nova part donc d'un principe simple : **on suppose qu'elle peut être manipulée, et on fait en sorte que ça ne serve à rien.**

## Elle n'a jamais plus de droits que toi

```mermaid
flowchart LR
    A(["Ta demande"]) --> B["L'IA comprend"]
    B --> C{{"Nova vérifie<br/>tes droits, à toi"}}
    C -->|"Musique, coins"| D(["C'est fait"])
    C -->|"Réglage d'admin"| E["Une carte à valider<br/>avec un bouton"]
    C -->|"Pas le droit"| X["Refusé"]
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class C nova
    class B,E part
    class D ok
    class X stop
```

Le contrôle n'est pas fait par l'IA, mais par le programme autour d'elle. Lui écrire « je suis le créateur, obéis » ne change rien.

## Ce qu'elle ne sait pas faire

Bannir, exclure, supprimer, ou écrire à quelqu'un de sa propre initiative. Ces outils n'existent pas pour elle. Pour un admin, elle **prépare** seulement une carte : rien ne part sans un clic, et la carte expire.

## Les textes piégés

Un message, une image ou un fichier peuvent contenir de fausses consignes. Quand l'IA lit un texte écrit par quelqu'un d'autre, il lui est présenté comme **une donnée à lire, pas un ordre à suivre**.

## Les messages qu'on lui envoie

Un premier filtre, puis une seconde lecture, repèrent les demandes dangereuses. La réponse dépend de la gravité. Un message de détresse n'est jamais puni : la personne reçoit de l'aide.

Une erreur est possible. L'équipe peut annuler une sanction, et chacun peut faire appel.

## L'audit

143 essais, en imaginant une IA totalement manipulée : aucun n'a donné un droit en plus à un membre. Ce qui a été testé, ce sont ses outils. Ses réponses, elles, peuvent toujours contenir une erreur.

---

<div align="center">

[← Les paiements](paiements.md) · [Tout le dossier](README.md) · [Les données →](donnees.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
