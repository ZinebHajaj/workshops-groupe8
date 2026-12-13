# Workshop 6 — Analyse CVE et réponse à incident

**Contribution :** Hasna — analyse des vulnérabilités et réponse  
**Lab :** installation Wazuh existante et agent Linux partagé `cible-ssh-01`

> **Origine des preuves :** les captures et la mise à jour présentées ici proviennent d’une séance antérieure réalisée par Lhoussaine. Ce document est une analyse préparée à partir de ses preuves, à relire et compléter par Hasna. Il ne prétend pas qu’elle a exécuté les commandes ou réalisé les captures. Les états affichés sont historiques et ne garantissent pas l’état actuel du lab.

## 1. Objectif et périmètre

Analyser un finding de vulnérabilité identifié par Wazuh, comparer les versions et les preuves disponibles après une mise à jour, puis proposer une réponse à incident. Un finding est une corrélation à étudier : ce n’est pas une preuve qu’une machine a été compromise ni qu’une vulnérabilité a été exploitée.

L’équipe utilise un seul environnement Wazuh existant sur le Linux de Lhoussaine, avec un agent partagé. L’analyse ci-dessous utilise des preuves historiques ; aucun nouveau déploiement, aucune nouvelle VM et aucune réinstallation d’un paquet vulnérable ne sont nécessaires.

## 2. Inventaire initial

La capture historique montre trois résultats pour `yt-dlp` version `2026.3.17` sur l’agent `cible-ssh-01`, dont **CVE-2026-50574**. Les deux autres lignes sont des findings distincts et ne sont pas évaluées dans ce document.

![Inventaire initial — capture historique de Lhoussaine](screenshots/01-vulnerability-inventory.png)

Dans le détail de CVE-2026-50574, Wazuh affiche l’agent, le paquet `yt-dlp`, la version `2026.3.17`, un chemin Python et des références. Il qualifie cet élément de type `pypi` dans cette vue ; la provenance effective et la méthode de mise à jour doivent être vérifiées indépendamment.

![Détails de la CVE et du paquet — capture historique de Lhoussaine](screenshots/02-cve-details.png)

## 3. Analyse de CVE-2026-50574

| Élément | Information observée ou source |
|---|---|
| Produit | `yt-dlp` |
| Sévérité affichée | High |
| Score affiché | CVSS 3.1 : 8,3 |
| Condition affichée par Wazuh | version inférieure à `2026.6.9` |
| Correction amont | `yt-dlp` `2026.06.09` ou version ultérieure |
| Référence | [Avis officiel yt-dlp GHSA-vx4q-3cr2-7cg2](https://github.com/yt-dlp/yt-dlp/security/advisories/GHSA-vx4q-3cr2-7cg2) |

L’avis amont décrit un risque d’écriture arbitraire de fichiers lié à l’utilisation d’`aria2c` avec certains téléchargements fragmentés ; les conséquences dépendent des conditions indiquées dans l’avis. La présence du finding ne démontre pas qu’un téléchargement vulnérable a eu lieu ni qu’un code a été exécuté.

![Sévérité, condition et références — capture historique de Lhoussaine](screenshots/03-cve-severity-reference.png)

## 4. Mise à jour et vérification historique

Lors de la séance antérieure, Lhoussaine a mis à jour le paquet Ubuntu `yt-dlp` vers `2026.08.19-1~bpo26.04.1`. La capture suivante montre ensuite deux entrées de types différents dans l’inventaire Wazuh : le paquet Debian à cette version et une entrée Python à `2026.8.19`. Il faut distinguer les deux installations et vérifier leur provenance avant toute conclusion ou modification supplémentaire.

![Versions après mise à jour dans l’inventaire — capture historique de Lhoussaine](screenshots/04-package-after-update.png)

Une recherche ultérieure dans l’inventaire courant de cette séance ne renvoyait aucun résultat pour le filtre suivant :

```text
package.name: "yt-dlp" AND vulnerability.id: "CVE-2026-50574"
```

![Aucun résultat pour le filtre de cette CVE — capture historique de Lhoussaine](screenshots/05-cve-search-after-update.png)

**Interprétation prudente :** la nouvelle version inventoriée et l’absence de résultat pour ce filtre suggèrent une remédiation de ce finding. Aucun événement « Solved » ou « Fixed » n’a été trouvé avec la recherche effectuée. On ne peut donc pas affirmer qu’un événement de résolution a été observé, ni que les autres CVE sont corrigées. Une recherche vide ne démontre pas que le système est exempt de vulnérabilités ; la couverture, la synchronisation et les correctifs rétroportés du fournisseur doivent aussi être vérifiés.

## 5. Réponse à incident proposée

Les actions ci-dessous sont des **propositions**, pas des actions qui ont été réalisées ou une preuve de compromission :

1. **Qualifier :** vérifier l’agent, le paquet, la version, les conditions d’exploitation et le contexte d’utilisation.
2. **Préserver les preuves :** conserver les captures et journaux pertinents, avec leurs dates et leur provenance.
3. **Répondre avec autorisation :** faire évaluer par le propriétaire une mise à jour ou une autre mesure adaptée, après vérification de la source et des dépendances.
4. **Suivre :** vérifier les versions et résultats de l’inventaire, documenter les limites et réexaminer les findings restants.

Aucun blocage automatique ou autre action de réponse n’est revendiqué sans preuve.

## 6. Limites et conclusion

- Les captures documentent l’état observé lors d’une séance antérieure ; l’état actuel de l’agent et de son inventaire reste à vérifier.
- Les résultats Wazuh sont des pistes d’analyse et ne prouvent pas une exploitation.
- Les entrées `deb` et `pypi` doivent être interprétées séparément ; vérifier les éventuels correctifs du fournisseur.
- La version mise à jour et le résultat filtré vide suggèrent une correction du finding étudié, sans prouver un événement de résolution ni la correction d’autres CVE.
- Aucun rôle ou action n’est attribué à Hasna pour la séance historique ; elle doit revoir cette analyse, la compléter et confirmer ce qu’elle a elle-même fait ou observé.

## 7. Sources

- [Avis officiel yt-dlp — GHSA-vx4q-3cr2-7cg2](https://github.com/yt-dlp/yt-dlp/security/advisories/GHSA-vx4q-3cr2-7cg2)
- [Wazuh — fonctionnement de la détection des vulnérabilités](https://documentation.wazuh.com/current/user-manual/capabilities/vulnerability-detection/how-it-works.html)
- [Wazuh — inventaire système](https://documentation.wazuh.com/current/user-manual/capabilities/system-inventory/viewing-system-inventory-data.html)

## 8. Contenu du dossier

```text
workshop6-hasna/
├── README.md
└── screenshots/
    ├── 01-vulnerability-inventory.png
    ├── 02-cve-details.png
    ├── 03-cve-severity-reference.png
    ├── 04-package-after-update.png
    └── 05-cve-search-after-update.png
```
