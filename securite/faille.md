<img src="../images/entetes/securite-faille.png" alt="Si quelqu'un trouve une faille" width="100%">

# Si quelqu'un trouve une faille

![Jamais en public](https://img.shields.io/badge/Jamais_en_public-c0392b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3Qgd2lkdGg9IjE4IiBoZWlnaHQ9IjExIiB4PSIzIiB5PSIxMSIgcng9IjIiIHJ5PSIyIi8%2BIDxwYXRoIGQ9Ik03IDExVjdhNSA1IDAgMCAxIDEwIDB2NCIvPjwvc3ZnPg%3D%3D) ![/sos](https://img.shields.io/badge/%2Fsos-c0392b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEwIDhoLjAxIi8%2BIDxwYXRoIGQ9Ik0xMiAxMmguMDEiLz4gPHBhdGggZD0iTTE0IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik0xNiAxMmguMDEiLz4gPHBhdGggZD0iTTE4IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik02IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik03IDE2aDEwIi8%2BIDxwYXRoIGQ9Ik04IDEyaC4wMSIvPiA8cmVjdCB3aWR0aD0iMjAiIGhlaWdodD0iMTYiIHg9IjIiIHk9IjQiIHJ4PSIyIi8%2BPC9zdmc%2B) ![Publié après correction](https://img.shields.io/badge/Publi%C3%A9_apr%C3%A8s_correction-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTE1IDJINmEyIDIgMCAwIDAtMiAydjE2YTIgMiAwIDAgMCAyIDJoMTJhMiAyIDAgMCAwIDItMlY3WiIvPiA8cGF0aCBkPSJNMTQgMnY0YTIgMiAwIDAgMCAyIDJoNCIvPiA8cGF0aCBkPSJNMTAgOUg4Ii8%2BIDxwYXRoIGQ9Ik0xNiAxM0g4Ii8%2BIDxwYXRoIGQ9Ik0xNiAxN0g4Ii8%2BPC9zdmc%2B) [![Serveur support](https://img.shields.io/badge/Serveur_support-5865f2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/rjuRmGbFrP) [![Les règles](https://img.shields.io/badge/Les_r%C3%A8gles-3f7fe0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTQgMTVzMS0xIDQtMSA1IDIgOCAyIDQtMSA0LTFWM3MtMSAxLTQgMS01LTItOC0yLTQgMS00IDF6Ii8%2BIDxsaW5lIHgxPSI0IiB4Mj0iNCIgeTE9IjIyIiB5Mj0iMTUiLz48L3N2Zz4%3D)](../SECURITY.md)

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
