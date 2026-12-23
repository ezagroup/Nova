<img src="../images/entetes/audits.png" alt="Les audits de Nova" width="100%">

# Les audits

Nova est attaquée et chronométrée sur une copie, puis corrigée. Chaque audit est publié en entier : la méthode, les résultats, les corrections et les limites.

<div align="center">
<table>
<tr>
<td width="50%"><a href="securite-2026-12/README.md"><img src="../images/cartes/audit-securite.png" alt="Audit de sécurité, décembre 2026 : 21 failles trouvées, 21 corrigées, 3 271 essais sur le bot"></a></td>
<td width="50%"><a href="vitesse-2026-12/README.md"><img src="../images/cartes/audit-vitesse.png" alt="Audit de vitesse, décembre 2026 : 1 ms avant de répondre, 100 commandes par seconde, 0 commande perdue"></a></td>
</tr>
</table>
</div>

| Audit | Date | Ce qui a été testé | Résultat | |
|---|---|---|---|---|
| [**Sécurité**](securite-2026-12/README.md) | 23 décembre 2026 | Bot, site, paiements, IA, données, sauvegardes | 21 failles trouvées, 21 corrigées | [PDF](securite-2026-12/audit-securite-nova-2026-12.pdf) |
| [**Vitesse**](vitesse-2026-12/README.md) | 23 décembre 2026 | Commandes, panneaux, musique, IA, site, forte charge | 8 lenteurs corrigées, 100 commandes par seconde | [PDF](vitesse-2026-12/audit-vitesse-nova-2026-12.pdf) |

## Aller droit au but

| Sécurité | Vitesse |
|---|---|
| [La méthode](securite-2026-12/README.md#méthode) | [La méthode](vitesse-2026-12/README.md#méthode) |
| [Les 21 failles et leur correction](securite-2026-12/README.md#les-21-failles-et-leur-correction) | [Commandes et panneaux](vitesse-2026-12/README.md#commandes-et-panneaux) |
| [Les trois failles graves](securite-2026-12/README.md#les-trois-failles-graves) | [La musique](vitesse-2026-12/README.md#musique) |
| [Le site](securite-2026-12/README.md#le-site) | [L'intelligence artificielle](vitesse-2026-12/README.md#intelligence-artificielle) |
| [Ce qui a résisté](securite-2026-12/README.md#ce-qui-a-résisté) | [La forte charge](vitesse-2026-12/README.md#forte-charge) |
| [Les limites](securite-2026-12/README.md#limites) | [Les limites](vitesse-2026-12/README.md#limites) |

## Nos règles

1. **Sur une copie, jamais sur les vrais serveurs.** Aucun membre, aucun paiement réel n'est touché.
2. **Corrigé d'abord, publié ensuite.** Une faille encore ouverte n'est jamais décrite.
3. **Les mauvais résultats aussi.** Ce qui était lent, grave ou mal fait est écrit.
4. **Les limites sont dites.** Ce sont des audits internes, menés par EZA Group avec l'aide de Claude, une IA d'Anthropic. Un cabinet indépendant pourrait trouver autre chose.

> [!IMPORTANT]
> Tu as trouvé une faille ? N'ouvre pas de signalement public : suis la [marche à suivre](../SECURITY.md).

---

<div align="center">

[Accueil](../README.md) · [Audit de sécurité →](securite-2026-12/README.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
