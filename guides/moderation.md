<img src="../images/entetes/moderation.png" alt="Modération" width="100%">

# Modération

![Gratuit](https://img.shields.io/badge/Gratuit-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTIwIDYgOSAxN2wtNS01Ii8%2BPC9zdmc%2B) ![Pour les admins](https://img.shields.io/badge/Pour_les_admins-c24fd0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTExLjU2MiAzLjI2NmEuNS41IDAgMCAxIC44NzYgMEwxNS4zOSA4Ljg3YTEgMSAwIDAgMCAxLjUxNi4yOTRMMjEuMTgzIDUuNWEuNS41IDAgMCAxIC43OTguNTE5bC0yLjgzNCAxMC4yNDZhMSAxIDAgMCAxLS45NTYuNzM0SDUuODFhMSAxIDAgMCAxLS45NTctLjczNEwyLjAyIDYuMDJhLjUuNSAwIDAgMSAuNzk4LS41MTlsNC4yNzYgMy42NjRhMSAxIDAgMCAwIDEuNTE2LS4yOTR6Ii8%2BIDxwYXRoIGQ9Ik01IDIxaDE0Ii8%2BPC9zdmc%2B) ![Historique complet](https://img.shields.io/badge/Historique_complet-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTE1IDEyaC01Ii8%2BIDxwYXRoIGQ9Ik0xNSA4aC01Ii8%2BIDxwYXRoIGQ9Ik0xOSAxN1Y1YTIgMiAwIDAgMC0yLTJINCIvPiA8cGF0aCBkPSJNOCAyMWgxMmEyIDIgMCAwIDAgMi0ydi0xYTEgMSAwIDAgMC0xLTFIMTFhMSAxIDAgMCAwLTEgMXYxYTIgMiAwIDEgMS00IDBWNWEyIDIgMCAxIDAtNCAwdjJhMSAxIDAgMCAwIDEgMWgzIi8%2BPC9zdmc%2B) [![Documentation](https://img.shields.io/badge/Documentation-3f7fe0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEyIDd2MTQiLz4gPHBhdGggZD0iTTMgMThhMSAxIDAgMCAxLTEtMVY0YTEgMSAwIDAgMSAxLTFoNWE0IDQgMCAwIDEgNCA0IDQgNCAwIDAgMSA0LTRoNWExIDEgMCAwIDEgMSAxdjEzYTEgMSAwIDAgMS0xIDFoLTZhMyAzIDAgMCAwLTMgMyAzIDMgMCAwIDAtMy0zeiIvPjwvc3ZnPg%3D%3D)](https://nova.ezagroup.fr/docs/moderation)

Des sanctions claires, un message au membre, et un historique que toute ton équipe peut relire.

## Sanctionner

| Commande | Ce qu'elle fait |
|---|---|
| `/warn` | Avertit un membre |
| `/mute` · `/unmute` | L'empêche d'écrire et de parler pour un temps, ou lève l'exclusion |
| `/kick` | L'expulse |
| `/ban` · `/unban` | Le bannit, ou le débannit |

Le membre reçoit la raison en message privé, si ses messages sont ouverts. Nova respecte la hiérarchie : personne ne peut sanctionner quelqu'un de plus haut placé.

## Garder l'historique

`/sanctions` montre le passé d'un membre. Nova note **toutes** les sanctions qu'elle voit, d'où qu'elles viennent :

```mermaid
flowchart LR
    A(["Commande Nova"]) --> H{{"Historique"}}
    B(["Clic droit<br/>sur Discord"]) --> H
    C(["Autre bot"]) --> H
    D(["Protection<br/>automatique"]) --> H
    H --> E(["/sanctions"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class H nova
    class E ok
```

Chaque ligne garde le type, le modérateur, la raison et la durée. Il faut à Nova la permission **Voir les logs du serveur**.

## Reprendre le contrôle d'un salon

| Commande | Ce qu'elle fait |
|---|---|
| `/lock` · `/unlock` | Ferme ou rouvre le salon |
| `/slowmode` | Impose un délai entre deux messages, jusqu'à 6 heures |
| `/clear` | Supprime jusqu'à 100 messages récents (moins de 14 jours) |

> [!TIP]
> Commence petit : un avertissement, puis une exclusion temporaire. Et écris toujours une raison, elle servira au prochain modérateur.

Pour arrêter le spam et les raids sans rien faire : [la sécurité](securite.md).

---

<div align="center">

[← Sécurité](securite.md) · [Tous les guides](README.md) · [Rôles →](roles.md)

<sub><a href="https://nova.ezagroup.fr/docs/moderation">Documentation complète</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
