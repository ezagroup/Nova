<img src="../images/entetes/guide-bump.png" alt="Faire grandir son serveur" width="100%">

# Faire grandir son serveur

![Gratuit](https://img.shields.io/badge/Gratuit-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTIwIDYgOSAxN2wtNS01Ii8%2BPC9zdmc%2B) ![/bump](https://img.shields.io/badge//bump-3a3d52?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEwIDhoLjAxIi8%2BIDxwYXRoIGQ9Ik0xMiAxMmguMDEiLz4gPHBhdGggZD0iTTE0IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik0xNiAxMmguMDEiLz4gPHBhdGggZD0iTTE4IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik02IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik03IDE2aDEwIi8%2BIDxwYXRoIGQ9Ik04IDEyaC4wMSIvPiA8cmVjdCB3aWR0aD0iMjAiIGhlaWdodD0iMTYiIHg9IjIiIHk9IjQiIHJ4PSIyIi8%2BPC9zdmc%2B) [![L'annuaire](https://img.shields.io/badge/L%27annuaire-22a9bd?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMTAiLz4gPHBhdGggZD0iTTEyIDJhMTQuNSAxNC41IDAgMCAwIDAgMjAgMTQuNSAxNC41IDAgMCAwIDAtMjAiLz4gPHBhdGggZD0iTTIgMTJoMjAiLz48L3N2Zz4%3D)](https://nova.ezagroup.fr/serveurs) [![Documentation](https://img.shields.io/badge/Documentation-3f7fe0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEyIDd2MTQiLz4gPHBhdGggZD0iTTMgMThhMSAxIDAgMCAxLTEtMVY0YTEgMSAwIDAgMSAxLTFoNWE0IDQgMCAwIDEgNCA0IDQgNCAwIDAgMSA0LTRoNWExIDEgMCAwIDEgMSAxdjEzYTEgMSAwIDAgMS0xIDFoLTZhMyAzIDAgMCAwLTMgMyAzIDMgMCAwIDAtMy0zeiIvPjwvc3ZnPg%3D%3D)](https://nova.ezagroup.fr/docs/bump)

Un bump remet ton serveur **sous les yeux des autres** : en haut de l'annuaire du site, et chez les serveurs du réseau Nova.

```mermaid
flowchart TB
    A(["/bump"]) --> B{{"Nova"}}
    B --> C["L'annuaire<br/>du site"]
    B --> D["Les serveurs<br/>du réseau"]
    B --> E["Des coins pour<br/>la personne"]
    B --> F["Un rappel quand<br/>c'est de nouveau possible"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class B nova
    class C,D,F part
    class E ok
```

## Installer le bump

1. **Inscris ton serveur** : `/config`, puis la vitrine du site. Il faut une description, une catégorie et une invitation **permanente**.
2. **Active le réseau** : `/bump`, puis **Réglages**. Choisis le salon où arrivent les cartes des autres.
3. **Règle le rappel** : le salon, et un rôle à prévenir si tu veux.
4. **Bumpe** : une fois toutes les 2 heures, par n'importe quel membre.

## Une fiche qui donne envie

| À faire | À éviter |
|---|---|
| Dire **ce qu'on fait** chez toi, dès la première phrase | « Le meilleur serveur de France » |
| Une bannière lisible | Une image trop chargée |
| La bonne catégorie | Une catégorie populaire mais fausse |
| Une invitation permanente | Une invitation qui expire : elle bloque le bump |

## Comment ta carte voyage

Le réseau est **donnant-donnant** : ta carte part chez les autres seulement si tu reçois les leurs. Pour ne noyer personne :

- elle part au 1er bump, puis tous les 5 bumps (3 avec Premium) ;
- jamais plus d'une fois par 24 h dans un même salon (12 h avec Premium) ;
- la nouvelle carte **remplace** l'ancienne ;
- chaque serveur choisit les styles qu'il accepte.

## Les règles

Pas de serveur réservé aux adultes, pas de description insultante, pas d'invitation qui mène ailleurs, et pas de triche avec plusieurs comptes. Une carte gênante se signale en un clic.

## Pour aller plus loin

- **Récompense tes membres** : le bump rapporte des coins, 50 par défaut. [L'économie](economie.md)
- **Soigne l'arrivée** : un nouveau bien accueilli reste plus souvent. [L'accueil](accueil.md)

---

<div align="center">

[← Bien parler à l'IA](bien-parler-a-l-ia.md) · [Tous les guides](README.md) · [Le tour du site →](site.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
