<img src="../images/entetes/securite-connexion.png" alt="Se connecter au site" width="100%">

# Se connecter au site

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
