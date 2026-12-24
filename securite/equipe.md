<img src="../images/entetes/securite-equipe.png" alt="Ce que l'équipe Nova peut faire" width="100%">

# Ce que l'équipe Nova peut faire

Une équipe qui aide a besoin d'outils. Ces outils ne doivent pas devenir un danger.

## Chacun son rôle

L'équipe est divisée en pôles : support, modération, finance, technique… Chaque droit est donné séparément. Voir un achat et le rembourser, par exemple, sont deux droits différents.

Chaque action importante laisse une trace : qui, quoi, quand.

## Entrer sur ton serveur

```mermaid
flowchart LR
    A(["L'équipe demande<br/>avec une raison"]) --> B{{"Le propriétaire<br/>décide"}}
    B -->|"Non"| X["Rien ne se passe"]
    B -->|"Oui"| C["Accès limité<br/>dans le temps"]
    C --> D["Journal de chaque<br/>action, en direct"]
    D --> E(["Rôle retiré<br/>tout seul à la fin"])
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class B nova
    class C,D part
    class E ok
    class X stop
```

- **Seul le propriétaire** peut accepter. Un admin du serveur ne suffit pas.
- Il peut **arrêter l'accès quand il veut**.
- Il reçoit **le journal complet**, et peut le relire plus tard.

## Pendant un raid

L'équipe anti-raid voit des nombres, pas la liste de tes membres. [En détail](raids.md)

## Un compte de l'équipe volé ?

Les outils les plus puissants, ceux qui exécutent du code ou agissent partout à la fois, sont **désactivés sur la version en ligne**. Voler le compte Discord de quelqu'un, même du créateur, ne suffit pas à les utiliser. C'est l'une des corrections de l'audit.

## Être exclu de Nova

Une personne exclue reçoit la raison et la date de fin, et peut **faire appel** depuis son message privé. Une personne de l'équipe lit chaque appel.

---

<div align="center">

[← Les tickets](tickets.md) · [Tout le dossier](README.md) · [Mettre à jour sans rien casser →](mises-a-jour.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
