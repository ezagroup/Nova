<img src="../images/entetes/securite-connexion.png" alt="Se connecter au site" width="100%">

# Se connecter au site

![Sans mot de passe](https://img.shields.io/badge/Sans_mot_de_passe-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3Qgd2lkdGg9IjE4IiBoZWlnaHQ9IjExIiB4PSIzIiB5PSIxMSIgcng9IjIiIHJ5PSIyIi8%2BIDxwYXRoIGQ9Ik03IDExVjdhNSA1IDAgMCAxIDEwIDB2NCIvPjwvc3ZnPg%3D%3D) ![Session en empreinte](https://img.shields.io/badge/Session_en_empreinte-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTIwIDEzYzAgNS0zLjUgNy41LTcuNjYgOC45NWExIDEgMCAwIDEtLjY3LS4wMUM3LjUgMjAuNSA0IDE4IDQgMTNWNmExIDEgMCAwIDEgMS0xYzIgMCA0LjUtMS4yIDYuMjQtMi43MmExLjE3IDEuMTcgMCAwIDEgMS41MiAwQzE0LjUxIDMuODEgMTcgNSAxOSA1YTEgMSAwIDAgMSAxIDF6Ii8%2BIDxwYXRoIGQ9Im05IDEyIDIgMiA0LTQiLz48L3N2Zz4%3D) ![Clé Discord oubliée](https://img.shields.io/badge/Cl%C3%A9_Discord_oubli%C3%A9e-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTMgNmgxOCIvPiA8cGF0aCBkPSJNMTkgNnYxNGMwIDEtMSAyLTIgMkg3Yy0xIDAtMi0xLTItMlY2Ii8%2BIDxwYXRoIGQ9Ik04IDZWNGMwLTEgMS0yIDItMmg0YzEgMCAyIDEgMiAydjIiLz4gPGxpbmUgeDE9IjEwIiB4Mj0iMTAiIHkxPSIxMSIgeTI9IjE3Ii8%2BIDxsaW5lIHgxPSIxNCIgeDI9IjE0IiB5MT0iMTEiIHkyPSIxNyIvPjwvc3ZnPg%3D%3D) ![Connexion Discord](https://img.shields.io/badge/Connexion_Discord-5865f2?style=flat-square&logo=discord&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white)

Tu te connectes avec Discord. **Nova ne voit jamais ton mot de passe** : elle ne pourrait pas le perdre.

```mermaid
flowchart LR
    A(["Tu cliques sur<br/>Se connecter"]) --> B["Discord te demande<br/>ton accord"]
    B --> C{{"Nova vérifie que<br/>la demande vient de toi"}}
    C --> D["Elle lit ton pseudo<br/>et tes serveurs"]
    D --> E(["Session ouverte,<br/>clé Discord oubliée"])
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class C nova
    class B,D part
    class E ok
```

## Ce que Nova demande à Discord

Ton identité (pseudo, photo) et la liste de tes serveurs. Pas tes messages, pas tes amis, pas ton adresse mail.

## Ta session

- **Elle est écrite dans un cookie que les scripts d'une page ne peuvent pas lire.**
- **Dans la base, seule son empreinte est gardée.** Une empreinte ne permet pas de retrouver l'original : même avec une copie de la base, personne ne pourrait se connecter à ta place.
- **Elle a une fin.** Passé son délai, il faut se reconnecter.
- **Se déconnecter la supprime vraiment**, pas seulement dans ton navigateur.

## Après la connexion

Tu reviens toujours sur le site de Nova. Un lien piégé ne peut pas te renvoyer ailleurs : c'était possible avant l'audit, c'est corrigé.

## Ce que tu vois

Tes achats, tes tickets, tes serveurs. Une page qui n'est pas à toi répond la même chose qu'une page qui n'existe pas : on ne peut pas deviner ce que quelqu'un d'autre possède.

---

<div align="center">

[← Le site](site.md) · [Tout le dossier](README.md) · [Les paiements →](paiements.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
