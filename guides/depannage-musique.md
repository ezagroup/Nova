<img src="../images/entetes/guide-depannage.png" alt="La musique ne marche pas ?" width="100%">

# La musique ne marche pas ?

[![Nova Lavalink](https://img.shields.io/badge/Nova_Lavalink-0e0f13?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iNCIgeT0iNCIgd2lkdGg9IjE2IiBoZWlnaHQ9IjE2IiByeD0iNCIgZmlsbD0id2hpdGUiLz48L3N2Zz4%3D)](https://status-lavalink.ezagroup.org) [![Statut de la musique](https://img.shields.io/badge/Statut_de_la_musique-2f9e5b?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3Qgd2lkdGg9IjIwIiBoZWlnaHQ9IjgiIHg9IjIiIHk9IjIiIHJ4PSIyIiByeT0iMiIvPjxyZWN0IHdpZHRoPSIyMCIgaGVpZ2h0PSI4IiB4PSIyIiB5PSIxNCIgcng9IjIiIHJ5PSIyIi8%2BPGxpbmUgeDE9IjYiIHgyPSI2LjAxIiB5MT0iNiIgeTI9IjYiLz48bGluZSB4MT0iNiIgeDI9IjYuMDEiIHkxPSIxOCIgeTI9IjE4Ii8%2BPC9zdmc%2B)](https://status-lavalink.ezagroup.org) ![/report](https://img.shields.io/badge//report-3a3d52?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEwIDhoLjAxIi8%2BIDxwYXRoIGQ9Ik0xMiAxMmguMDEiLz4gPHBhdGggZD0iTTE0IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik0xNiAxMmguMDEiLz4gPHBhdGggZD0iTTE4IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik02IDhoLjAxIi8%2BIDxwYXRoIGQ9Ik03IDE2aDEwIi8%2BIDxwYXRoIGQ9Ik04IDEyaC4wMSIvPiA8cmVjdCB3aWR0aD0iMjAiIGhlaWdodD0iMTYiIHg9IjIiIHk9IjQiIHJ4PSIyIi8%2BPC9zdmc%2B)

Suis les étapes dans l'ordre. Dans la plupart des cas, tu t'arrêteras à la première ou à la deuxième.

```mermaid
flowchart TB
    A(["Pas de son"]) --> B{{"Un autre titre<br/>marche ?"}}
    B -->|oui| C["C'est la vidéo :<br/>prends une autre version"]
    B -->|non| D{{"La page de statut<br/>est verte ?"}}
    D -->|non| E["Une panne est en cours,<br/>on est dessus"]
    D -->|oui| F{{"Nova est dans<br/>ton salon ?"}}
    F -->|non| G["Vérifie ses<br/>permissions"]
    F -->|oui| H["Vérifie ton Discord<br/>et le volume"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class B,D,F nova
    class C,G,H ok
    class E stop
```

## 1. Essaie un autre titre

Une vidéo peut être retirée, bloquée dans un pays ou interdite aux plus jeunes. Cherche l'artiste **et** le titre pour tomber sur une autre version.

## 2. Regarde le statut

[status-lavalink.ezagroup.org](https://status-lavalink.ezagroup.org) montre les trois serveurs de musique. **Un seul en panne ne suffit pas** à couper ta musique : les autres prennent le relais.

## 3. Vérifie les permissions

| Permission | Sans elle |
|---|---|
| **Voir le salon** | Nova ne trouve pas ton vocal |
| **Se connecter** | Elle ne peut pas entrer |
| **Parler** | Elle entre, mais on n'entend rien |

Regarde aussi les réglages **du salon** : ils passent avant ceux du rôle. Un salon plein bloque Nova également.

## 4. Vérifie de ton côté

- Nova est peut-être **muette pour toi seul** : clic droit sur elle, puis le volume.
- Le mauvais casque ou haut-parleur est choisi dans Discord.
- Le titre est en pause, ou `/volume` est à zéro.

## Les cas particuliers

| Ce que tu vois | Pourquoi |
|---|---|
| **La musique s'arrête quand tout le monde part** | C'est voulu, pour ne pas jouer dans le vide |
| **Elle s'est coupée une ou deux secondes** | Un relais entre serveurs, ou une mise à jour |
| **Un lien Spotify lance une autre version** | Spotify ne laisse pas les bots diffuser sa musique : Nova cherche le même titre ailleurs |
| **Nova joue déjà dans un autre salon** | Elle ne peut être que dans un seul vocal par serveur |
| **L'IA vocale ne démarre pas** | Arrête d'abord la musique, elles partagent la même connexion |

## Toujours rien ?

`/report`, avec **le titre**, **l'heure** et **ce que Nova a répondu**. L'équipe retrouve bien plus vite. [Comment bien signaler](signaler.md)

---

<div align="center">

[← Les paroles en direct](paroles.md) · [Tous les guides](README.md) · [Bien parler à l'IA →](bien-parler-a-l-ia.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
