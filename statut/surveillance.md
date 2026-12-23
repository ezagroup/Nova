<img src="../images/entetes/statut-surveillance.png" alt="Qui surveille Nova ?" width="100%">

# Qui surveille Nova ?

[![Better Stack](https://img.shields.io/badge/Better_Stack-4f46b8?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTcgMTh2LTZhNSA1IDAgMSAxIDEwIDB2NiIvPiA8cGF0aCBkPSJNNSAyMWExIDEgMCAwIDAgMSAxaDEyYTEgMSAwIDAgMCAxLTF2LTFhMiAyIDAgMCAwLTItMkg3YTIgMiAwIDAgMC0yIDJ6Ii8%2BIDxwYXRoIGQ9Ik0yMSAxMmgxIi8%2BIDxwYXRoIGQ9Ik0xOC41IDQuNSAxOCA1Ii8%2BIDxwYXRoIGQ9Ik0yIDEyaDEiLz4gPHBhdGggZD0iTTEyIDJ2MSIvPiA8cGF0aCBkPSJtNC45MjkgNC45MjkuNzA3LjcwNyIvPiA8cGF0aCBkPSJNMTIgMTJ2NiIvPjwvc3ZnPg%3D%3D)](https://betterstack.com) [![Render](https://img.shields.io/badge/Render-3a3d52?style=flat-square&logo=render&logoColor=white)](https://render.com) [![Cloudflare](https://img.shields.io/badge/Cloudflare-f38020?style=flat-square&logo=cloudflare&logoColor=white)](https://www.cloudflare.com/fr-fr/) ![Toutes les 3 minutes](https://img.shields.io/badge/Toutes_les_3_minutes-3f7fe0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPGxpbmUgeDE9IjEwIiB4Mj0iMTQiIHkxPSIyIiB5Mj0iMiIvPiA8bGluZSB4MT0iMTIiIHgyPSIxNSIgeTE9IjE0IiB5Mj0iMTEiLz4gPGNpcmNsZSBjeD0iMTIiIGN5PSIxNCIgcj0iOCIvPjwvc3ZnPg%3D%3D)

Un bot en panne ne peut pas dire qu'il est en panne. Il faut donc **deux regards** : un dedans, un dehors.

```mermaid
flowchart TB
    N{{"Nova"}} -->|"se surveille"| I["Ses fonctions,<br/>sa base, sa musique"]
    B["Better Stack<br/>de l'extérieur"] -->|"toutes les<br/>3 minutes"| N
    B --> L["Les trois serveurs<br/>de musique"]
    L -->|"se testent<br/>toutes les 10 min"| L
    I --> S(["La page<br/>de statut"])
    B --> S
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class N nova
    class I,B,L part
    class S ok
```

## De l'intérieur

Nova connaît des choses que personne d'autre ne voit :

- **les commandes** : combien de temps elles mettent à répondre ;
- **l'IA** : la part de réponses qui échouent ;
- **la musique** : un titre refusé, un salon qui ne reçoit plus de son ;
- **la base de données** : le temps d'une lecture.

Quand la musique ou l'IA tombe, elle ouvre un incident sans attendre un humain.

## De l'extérieur

[Better Stack](https://betterstack.com) est un service indépendant. Depuis plusieurs endroits du monde, il demande régulièrement à Nova : « tu es là ? »

| Ce qu'il contrôle | La question posée |
|---|---|
| **Nova** | Est-ce que le site et le bot répondent ? |
| **La base de données** | Est-ce que Nova arrive à la lire ? |
| **Discord** | Est-ce que Nova est bien connectée ? |
| **Chaque serveur de musique** | Est-il en ligne ? |
| **La musique complète** | Connexion, recherche et lecture : est-ce que tout va ? |

Si une réponse ne vient pas, l'équipe est prévenue, **même si Nova est complètement arrêtée**.

## Éviter les fausses alertes

Un redémarrage dure moins d'une minute. Pour les serveurs de musique, Better Stack attend donc quelques minutes avant de déclarer une panne. À l'inverse, un service qui revient doit rester stable un moment avant d'être de nouveau vert.

## Ce que la surveillance ne voit pas

- **Ton serveur à toi.** Une permission manquante chez toi n'apparaît sur aucune page de statut : regarde [le dépannage](../guides/depannage-musique.md) ou [les questions fréquentes](../guides/faq.md).
- **La qualité du son.** Un contrôle dit que ça joue, pas que c'est beau.
- **Une panne très courte**, entre deux contrôles.

---

<div align="center">

[← Pendant un incident](incidents.md) · [Tout le dossier](README.md) · [L'historique →](historique.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
