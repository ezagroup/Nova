<img src="../images/entetes/beta-apres-le-test.png" alt="Après le test" width="100%">

# Après le test

![Rien ne sort tout seul](https://img.shields.io/badge/Rien_ne_sort_tout_seul-c0392b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMTAiLz4gPHBhdGggZD0ibTQuOSA0LjkgMTQuMiAxNC4yIi8%2BPC9zdmc%2B) ![Une personne décide](https://img.shields.io/badge/Une_personne_d%C3%A9cide-c24fd0?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTE2IDIxdi0yYTQgNCAwIDAgMC00LTRINmE0IDQgMCAwIDAtNCA0djIiLz4gPGNpcmNsZSBjeD0iOSIgY3k9IjciIHI9IjQiLz4gPHBhdGggZD0iTTIyIDIxdi0yYTQgNCAwIDAgMC0zLTMuODciLz4gPHBhdGggZD0iTTE2IDMuMTNhNCA0IDAgMCAxIDAgNy43NSIvPjwvc3ZnPg%3D%3D) ![Google Gemini](https://img.shields.io/badge/Google_Gemini-8e75f0?style=flat-square&logo=googlegemini&logoColor=white) ![Un nouveau test si besoin](https://img.shields.io/badge/Un_nouveau_test_si_besoin-c98a12?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTMgMTJhOSA5IDAgMCAxIDktOSA5Ljc1IDkuNzUgMCAwIDEgNi43NCAyLjc0TDIxIDgiLz4gPHBhdGggZD0iTTIxIDN2NWgtNSIvPiA8cGF0aCBkPSJNMjEgMTJhOSA5IDAgMCAxLTkgOSA5Ljc1IDkuNzUgMCAwIDEtNi43NC0yLjc0TDMgMTYiLz4gPHBhdGggZD0iTTggMTZIM3Y1Ii8%2BPC9zdmc%2B)

```mermaid
flowchart LR
    A(["Le test<br/>se termine"]) --> B["Nova rassemble<br/>les réponses"]
    B --> C{{"L'équipe<br/>décide"}}
    C -->|"C'est bon"| D(["Ça sort pour<br/>tout le monde"])
    C -->|"À corriger"| E["Correction, puis<br/>un nouveau test"]
    E --> B
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class C nova
    class B,E part
    class D ok
```

## Le bilan

Nova compte les réponses et regroupe les bugs qui parlent du même problème, avec l'aide de Google Gemini. Si l'IA ne répond pas, chaque bug est simplement montré à part : aucun n'est perdu.

L'équipe voit combien de testeurs ont répondu, chaque problème avec le nombre de personnes touchées, et les idées.

## La décision

**L'IA ne décide de rien.** Elle range, et une personne de l'équipe choisit :

- **Sortir la nouveauté** pour tous les serveurs.
- **La corriger, puis refaire un test.** La nouvelle carte dit ce qui a changé.

## Et toi ?

La carte du test est mise à jour dans le salon des testeurs. Quand la nouveauté sort, Nova l'annonce là-bas en premier : c'est aussi ton travail.

---

<div align="center">

[← Ce qui est testé en premier](en-test.md) · [Tout le dossier](README.md) · [Le badge et ta place →](badge-et-place.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
