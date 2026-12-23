<img src="../images/entetes/coulisses-voix.png" alt="La voix, de l'intérieur" width="100%">

# La voix, de l'intérieur

[![Groq](https://img.shields.io/badge/Groq-e0533a?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTQgMTRhMSAxIDAgMCAxLS43OC0xLjYzbDkuOS0xMC4yYS41LjUgMCAwIDEgLjg2LjQ2bC0xLjkyIDYuMDJBMSAxIDAgMCAwIDEzIDEwaDdhMSAxIDAgMCAxIC43OCAxLjYzbC05LjkgMTAuMmEuNS41IDAgMCAxLS44Ni0uNDZsMS45Mi02LjAyQTEgMSAwIDAgMCAxMSAxNHoiLz48L3N2Zz4%3D)](https://groq.com) [![AssemblyAI](https://img.shields.io/badge/AssemblyAI-4b57d6?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEyIDJhMyAzIDAgMCAwLTMgM3Y3YTMgMyAwIDAgMCA2IDBWNWEzIDMgMCAwIDAtMy0zWiIvPiA8cGF0aCBkPSJNMTkgMTB2MmE3IDcgMCAwIDEtMTQgMHYtMiIvPiA8bGluZSB4MT0iMTIiIHgyPSIxMiIgeTE9IjE5IiB5Mj0iMjIiLz48L3N2Zz4%3D)](https://www.assemblyai.com) [![Voix Microsoft](https://img.shields.io/badge/Voix_Microsoft-0067b8?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTguOCAyMHYtNC4xbDEuOS4yYTIuMyAyLjMgMCAwIDAgMi4xNjQtMi4xVjguM0E1LjM3IDUuMzcgMCAwIDAgMiA4LjI1YzAgMi44LjY1NiAzLjA1NCAxIDQuNTVhNS43NyA1Ljc3IDAgMCAxIC4wMjkgMi43NThMMiAyMCIvPiA8cGF0aCBkPSJNMTkuOCAxNy44YTcuNSA3LjUgMCAwIDAgLjAwMy0xMC42MDMiLz4gPHBhdGggZD0iTTE3IDE1YTMuNSAzLjUgMCAwIDAtLjAyNS00Ljk3NSIvPjwvc3ZnPg%3D%3D)](https://learn.microsoft.com/azure/ai-services/speech-service/) [![Google Traduction](https://img.shields.io/badge/Google_Traduction-4285f4?style=flat-square&logo=googletranslate&logoColor=white)](https://translate.google.com) [![DAVE](https://img.shields.io/badge/DAVE-5865f2?style=flat-square&logo=discord&logoColor=white)](https://daveprotocol.com)

Parler à Nova dans un salon, c'est demander à cinq technologies de se relayer en quelques secondes. Pour l'utiliser : [le guide](../guides/ia-vocale.md).

```mermaid
flowchart TB
    A(["Tu parles"]) --> B["Déchiffrer<br/>le son"]
    B --> C["Attendre<br/>la fin de la phrase"]
    C --> D["Transformer<br/>en texte"]
    D --> E{{"Ça commence<br/>par son nom ?"}}
    E -->|non| F["Oublié<br/>tout de suite"]
    E -->|oui| G["L'IA prépare<br/>une réponse courte"]
    G --> H["Le texte<br/>devient une voix"]
    H --> I(["Nova parle"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class E nova
    class B,C,D,G,H part
    class I ok
    class F stop
```

## Étape par étape

| Étape | Qui s'en occupe | Si ça ne répond pas |
|---|---|---|
| **Déchiffrer** | DAVE, le chiffrement du vocal de Discord | |
| **Du son au texte** | Groq | AssemblyAI prend la suite |
| **Réfléchir** | La même IA qu'à l'écrit | Un second modèle |
| **Du texte à la voix** | Les voix de Microsoft | Google prend la suite |

## Savoir quand tu as fini

Le plus délicat n'est pas de comprendre les mots, c'est de savoir **quand répondre**. Trop tôt, elle te coupe. Trop tard, c'est lourd. Nova attend un court silence.

Si plusieurs personnes parlent, chacune est écoutée à part : les phrases ne se mélangent pas.

## Reconnaître son nom

Pour savoir qu'on lui parle, Nova doit transformer chaque phrase en texte. Mais :

- **ce qui ne s'adresse pas à elle est oublié aussitôt** ;
- **aucun son n'est enregistré** par Nova ;
- **elle annonce qu'elle écoute** en arrivant ;
- **elle repart toute seule** si le salon est vide, ou si personne ne lui parle pendant 20 minutes.

> [!TIP]
> Préviens les gens du salon avant de lancer l'IA vocale. C'est la moindre des politesses.

## Pourquoi pas la musique en même temps ?

Discord ne donne à un bot qu'**une seule connexion vocale par serveur**. Nova joue, ou elle écoute.

---

<div align="center">

[← L'IA, de l'intérieur](ia.md) · [Tout le dossier](README.md) · [Les données et les sauvegardes →](donnees.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
