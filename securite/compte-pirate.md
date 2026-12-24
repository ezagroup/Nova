<img src="../images/entetes/securite-compte-pirate.png" alt="Quand un admin est piraté" width="100%">

# Quand un admin est piraté

Le pire scénario n'est pas un inconnu : c'est le compte d'un admin entre de mauvaises mains. Il a tous les droits, et il va vite.

## Comment Nova réagit

```mermaid
flowchart LR
    A(["Salons, rôles ou membres<br/>supprimés en série"]) --> B{{"Qui l'a fait ?<br/>Journal de Discord"}}
    B --> C["Trop d'actions<br/>en peu de temps"]
    C --> D(["Rôles retirés,<br/>ou expulsion"])
    C --> E["Alerte à l'équipe<br/>et au propriétaire"]
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class B nova
    class C,E part
    class D ok
```

- **Être admin ne protège pas.** Seuls le propriétaire et les personnes de confiance qu'il a choisies ne sont pas surveillés.
- **Supprimer compte plus que créer.** Installer un serveur ne doit pas déclencher l'alarme.
- **Nova ne devine pas.** Elle lit le journal d'audit de Discord pour savoir qui a agi. Si elle ne sait pas, elle le dit, et n'accuse personne.

## Les premiers gestes d'un pirate sont surveillés

Un compte volé commence souvent par couper les protections. Alors :

- **couper une protection** prévient l'équipe du serveur ;
- **ajouter une personne de confiance** aussi, et c'est réservé aux administrateurs ;
- **couper les logs** s'écrit dans les logs.

## Si ça t'arrive

1. Retire ses rôles à la personne concernée, même si c'est ton ami : c'est son compte qui agit, pas lui.
2. Dis-lui de changer son mot de passe Discord et d'activer la double authentification.
3. Ouvre le cahier du raid pour voir ce qui a été touché.
4. Appelle l'équipe Nova depuis l'alerte.

---

<div align="center">

[← Pendant un raid](raids.md) · [Tout le dossier](README.md) · [Les messages dangereux →](messages.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
