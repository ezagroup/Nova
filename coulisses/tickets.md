<img src="../images/entete-coulisses-tickets.png" alt="Les tickets, vus de l'intérieur" width="100%">

# Les tickets, vus de l'intérieur

Le guide pour les installer est [ici](../guides/tickets.md).

```mermaid
flowchart TB
    A(["Un membre<br/>ouvre un ticket"]) --> B{{"L'assistant IA<br/>cherche la réponse"}}
    B -->|il sait| C["Il répond"]
    B -->|il manque une info| D["Il la demande"]
    D --> B
    B -->|il ne sait pas| E["Il prévient l'équipe<br/>avec un résumé"]
    C --> F["Fermeture"]
    E --> G["Quelqu'un prend<br/>en charge"] --> F
    F --> H(["Transcription envoyée<br/>et avis du membre"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class B nova
    class C,D,E,F part
    class G ok
```

## L'assistant IA

- Il ne connaît que **ce que ton serveur lui a appris**.
- Il **se tait dès qu'un humain de l'équipe écrit**.
- Il **ne ferme jamais** un ticket et **ne sanctionne jamais**. C'est le membre ou l'équipe qui clique.
- S'il tombe en panne, il prévient l'équipe au lieu de rester muet.

## Les détails qui comptent

- **Une seule carte par ticket**, qui se met à jour, au lieu de dix messages.
- **La fermeture automatique** ne vise que les tickets où l'équipe a eu le dernier mot. Un membre qui attend une réponse n'est jamais fermé.
- **La transcription en ligne** demande une connexion avec Discord : seuls le membre et l'équipe peuvent la lire.

---

<div align="center">

[← La sécurité](securite.md) · [Tout le dossier](README.md) · [Les coins →](economie.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
