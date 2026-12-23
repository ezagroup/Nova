<img src="../images/entetes/support-vocal.png" alt="Support vocal" width="100%">

# Support vocal

![Gratuit](https://img.shields.io/badge/Gratuit-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTIwIDYgOSAxN2wtNS01Ii8%2BPC9zdmc%2B) ![Pour les admins](https://img.shields.io/badge/Pour_les_admins-c24fd0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTExLjU2MiAzLjI2NmEuNS41IDAgMCAxIC44NzYgMEwxNS4zOSA4Ljg3YTEgMSAwIDAgMCAxLjUxNi4yOTRMMjEuMTgzIDUuNWEuNS41IDAgMCAxIC43OTguNTE5bC0yLjgzNCAxMC4yNDZhMSAxIDAgMCAxLS45NTYuNzM0SDUuODFhMSAxIDAgMCAxLS45NTctLjczNEwyLjAyIDYuMDJhLjUuNSAwIDAgMSAuNzk4LS41MTlsNC4yNzYgMy42NjRhMSAxIDAgMCAwIDEuNTE2LS4yOTR6Ii8%2BIDxwYXRoIGQ9Ik01IDIxaDE0Ii8%2BPC9zdmc%2B) ![/voc-support](https://img.shields.io/badge/%2Fvoc--support-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEwIDhoLjAxIi8%2BIDxwYXRoIGQ9Ik0xMiAxMmguMDEiLz4gPHBhdGggZD0iTTE0IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik0xNiAxMmguMDEiLz4gPHBhdGggZD0iTTE4IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik02IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik03IDE2aDEwIi8%2BIDxwYXRoIGQ9Ik04IDEyaC4wMSIvPiA8cmVjdCB3aWR0aD0iMjAiIGhlaWdodD0iMTYiIHg9IjIiIHk9IjQiIHJ4PSIyIi8%2BPC9zdmc%2B) [![Documentation](https://img.shields.io/badge/Documentation-3f7fe0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEyIDd2MTQiLz4gPHBhdGggZD0iTTMgMThhMSAxIDAgMCAxLTEtMVY0YTEgMSAwIDAgMSAxLTFoNWE0IDQgMCAwIDEgNCA0IDQgNCAwIDAgMSA0LTRoNWExIDEgMCAwIDEgMSAxdjEzYTEgMSAwIDAgMS0xIDFoLTZhMyAzIDAgMCAwLTMgMyAzIDMgMCAwIDAtMy0zeiIvPjwvc3ZnPg%3D%3D)](https://nova.ezagroup.fr/docs/support-vocal)

Une salle d'attente vocale. Le membre rejoint le salon, ton équipe est prévenue, et un clic suffit pour l'accueillir.

```mermaid
flowchart TB
    A(["Un membre rejoint<br/>la salle d'attente"]) --> B{{"Nova prévient<br/>l'équipe"}}
    B -->|Accepter| C(["Il est déplacé<br/>dans ton salon"])
    B -->|Refuser| D(["La demande<br/>est fermée"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class B nova
    class C ok
    class D stop
```

## L'installer

1. Crée un salon vocal, par exemple « Attente support ».
2. Tape `/voc-support config`, et choisis la salle d'attente, le salon où prévenir l'équipe et le rôle support.
3. Tape `/voc-support on`.

`/voc-support status` montre les réglages, et `/voc-support off` met en pause.

## Bon à savoir

- Pour accepter, il faut **déjà être dans un salon vocal** : c'est là que le membre te rejoint.
- Si le membre s'en va, la demande se met à jour toute seule.
- Nova a besoin de la permission **Déplacer des membres**.

> [!NOTE]
> Garde le salon des demandes caché aux membres, et choisis un rôle support : lui seul pourra accepter ou refuser.

---

<div align="center">

[← Tickets](tickets.md) · [Tous les guides](README.md) · [Accueil et messages →](accueil.md)

<sub><a href="https://nova.ezagroup.fr/docs/support-vocal">Documentation complète</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
