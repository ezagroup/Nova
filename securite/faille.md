<img src="../images/entetes/securite-faille.png" alt="Si quelqu'un trouve une faille" width="100%">

# Si quelqu'un trouve une faille

Aucun programme n'est parfait. Ce qui compte, c'est ce qu'on fait quand on l'apprend.

```mermaid
flowchart LR
    A(["Signalement<br/>privé"]) --> B["On refait le problème<br/>sur une copie"]
    B --> C{{"Correction"}}
    C --> D["Même attaque,<br/>encore une fois"]
    D --> E["Un test pour<br/>qu'elle ne revienne pas"]
    E --> F(["Mise en ligne,<br/>puis publication"])
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class C nova
    class B,D,E part
    class F ok
```

## Nous prévenir

Dans Discord, tape `/sos` et choisis **« Faille de sécurité ou compte piraté »**. Si Nova ne répond pas, ouvre un ticket sur le [serveur support](https://discord.gg/rjuRmGbFrP). **Jamais en public** : quelqu'un pourrait s'en servir avant la correction. [Les règles](../SECURITY.md)

## Dans quel ordre on corrige

| Gravité | Définition |
|---|---|
| **Grave** | Donne des droits importants, ou peut toucher beaucoup de serveurs |
| **Moyenne** | Demande des conditions particulières, ou a un effet limité |
| **Faible** | Abus mineur, ou risque surtout théorique |

## On regarde aussi derrière

Une faille corrigée a peut-être servi. On relit les journaux pour le savoir, et on dit ce qu'on a trouvé, **même quand on ne peut pas conclure**.

## Puis on publie

Les 21 failles de décembre 2026 sont dans [le rapport](../audits/securite-2026-12/README.md), avec leur cause et leur correction. Une faille encore ouverte n'y figure pas : la décrire aiderait surtout ceux qui voudraient l'utiliser.

---

<div align="center">

[← Rester debout](pannes.md) · [Tout le dossier](README.md) · [Protéger ton serveur →](ton-serveur.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
