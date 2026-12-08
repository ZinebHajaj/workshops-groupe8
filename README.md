# Workshop 6 — Threat Detection

**Auteure du document :** Zineb (Membre 2, détection des menaces)
**Lab :** installation Wazuh existante de Lhoussaine, agent Linux partagé `cible-ssh-01`

> **Origine des preuves :** les tests et les captures de ce dossier ont été réalisés par **Lhoussaine** lors d'une séance antérieure, le **6 décembre 2026**. Zineb a rédigé l'analyse à partir de ces preuves. Elle n'a pas exécuté ces tests et n'a pas pris ces captures. Les captures sont historiques : elles ne montrent pas l'état actuel du lab.

## 1. Objective

Ce travail explique comment Wazuh détecte des événements SSH suspects et collecte une activité `sudo`, puis comment qualifier ces alertes dans leur contexte.

L'équipe utilise un seul lab : une installation Wazuh existante sur le Linux de Lhoussaine et un agent partagé, `cible-ssh-01`. Aucune nouvelle machine virtuelle n'est utilisée. Dans l'équipe, Lhoussaine s'occupe de la plateforme et de l'agent, Zineb de la détection des menaces, et Hasna des CVE et de la réponse.

## 2. Scenario and authorization

**Scénario.** Le scénario SSH est **fictif**. Il repose sur des lignes de journal écrites pour un test, avec un utilisateur inexistant (`workshop6-simulation`), l'adresse source `192.0.2.50` (adresse réservée à la documentation) et le marqueur `[WORKSHOP6 TEST]`. Aucune vraie tentative de connexion SSH n'est affirmée dans ce document.

**Périmètre.** Le test concerne uniquement l'agent `cible-ssh-01` du lab de Lhoussaine, qui est le propriétaire du poste. Les événements ont été collectés par le manager `wazuh.manager` (source `journald`).

**Autorisation et limites des preuves.** Avant un test live, il est recommandé de vérifier les réponses automatiques (Active Response) et d'obtenir l'accord du propriétaire. Les captures disponibles ne montrent pas cette vérification, donc ce document ne peut pas l'affirmer. Lhoussaine a donné son accord pour que ses captures soient réutilisées avec attribution.

## 3. Rule testing

**`wazuh-logtest` n'a pas été utilisé dans les preuves de ce dossier.** Aucune capture ne montre la sortie de cet outil, et ce document ne prétend donc pas qu'un test logtest a été fait.

`wazuh-logtest` sert à vérifier comment les décodeurs et les règles interprètent des lignes de test. Il ne crée **pas à lui seul** une alerte indexée dans le dashboard : une alerte indexée apparaît dans **Threat Hunting → Events** seulement quand l'événement passe par le circuit normal de collecte.

**Règle réellement observée : 5710.** La capture 01 est la fiche de la règle dans la page **Rules** du dashboard (ce n'est pas une sortie logtest). Elle indique :

- description : « sshd: Attempt to login using a non-existent user » ;
- niveau : **5** ;
- fichier : `0095-sshd_rules.xml` ;
- condition de correspondance : `illegal user|invalid user` ;
- techniques MITRE affichées : Password Guessing et SSH.

Cette fiche décrit ce que la règle peut détecter. Elle ne prouve pas qu'une attaque a eu lieu.

![Fiche de la règle 5710 dans Wazuh — capture de Lhoussaine, 6 déc. 2026](/workshop6-zineb/screenshots/01-ssh-rule-details.png)

## 4. Simulated SSH alert

### Alerte 5710 (niveau 5)

La capture 02 montre une alerte de la règle **5710** :

| Champ | Valeur observée |
|---|---|
| Agent | `cible-ssh-01` (id 001) |
| Règle | 5710, niveau 5 — « sshd: Attempt to login using a non-existent user » |
| Adresse source | `192.0.2.50` |
| Port source | `57238` |
| Utilisateur visé | `workshop6-simulation` |
| Message (`full_log`) | `Invalid user workshop6-simulation from 192.0.2.50 port 57238 [WORKSHOP6 TEST]` |
| Date du journal | 6 déc. 2026, 17:36:27 |

![Détails de l'alerte 5710 — capture de Lhoussaine](/workshop6-zineb/screenshots/02-ssh-alert-details.png)

La capture 05 est la suite du même document d'alerte (horodatage 6 déc. 2026, 17:36:29). Elle montre les champs MITRE : **T1110.001** et **T1021.004**, tactiques *Credential Access* et *Lateral Movement*, techniques *Password Guessing* et *SSH*. Une association MITRE aide à classer l'événement ; elle ne prouve pas à elle seule qu'une technique malveillante a été exécutée.

![Champs MITRE de l'alerte 5710 — capture de Lhoussaine](/workshop6-zineb/screenshots/05-rule-and-mitre.png)

### Alerte de corrélation 5712 (niveau 10)

La capture 03 montre une alerte de la règle **5712**, de niveau **10** :

- description : « sshd: brute force trying to get access to the system. Non existent user. » ;
- agent `cible-ssh-01`, adresse source `192.0.2.50`, utilisateur `workshop6-simulation` ;
- `rule.frequency` égal à **8** ;
- le champ `previous_output` contient plusieurs lignes précédentes portant le marqueur `[WORKSHOP6 TEST]` ;
- date du journal : 6 déc. 2026, 17:44:12.

Cette alerte regroupe des messages répétés du test. Elle date d'un **essai différent** de l'alerte 5710 des captures 02 et 05 (heure et numéro de processus différents). Les deux alertes ne se suivent donc pas dans une même série.

![Alerte de corrélation 5712 — capture de Lhoussaine](/workshop6-zineb/screenshots/03-ssh-correlation.png)

**Ces événements sont simulés.** Ils ne prouvent pas une attaque réelle.

## 5. Sudo event

La capture 04 montre une alerte de la règle **5402** (« Successful sudo to ROOT executed. »), du 6 déc. 2026 à 17:27 :

- utilisateur : `ouzziki`, devenu `root` via `sudo` ;
- terminal : `/dev/pts/0` ;
- commande affichée : `/usr/bin/tail -n 100 /var/ossec/logs/ossec.log` ;
- commentaire du décodeur : « First time user executed the sudo command ».

Cette commande consulte un journal et ne modifie rien. La capture ne montre pas la commande `/usr/bin/id` : la commande réellement visible est `tail`.

Un `sudo` légitime ne prouve pas une attaque ni une élévation de privilèges malveillante. Pour le qualifier, il faut regarder la commande, l'utilisateur et le contexte. Ici, les captures montrent un utilisateur du poste qui consulte un journal du lab.

![Événement sudo (règle 5402) — capture de Lhoussaine](/workshop6-zineb/screenshots/04-sudo-event.png)

## 6. Results and limitations

**Captures et attribution.** Toutes les captures ont été réalisées par Lhoussaine le 6 décembre 2026 sur son poste, et réutilisées ici avec son accord.

| Fichier | Contenu |
|---|---|
| `01-ssh-rule-details.png` | Fiche de la règle 5710 |
| `02-ssh-alert-details.png` | Alerte 5710 |
| `03-ssh-correlation.png` | Alerte de corrélation 5712 |
| `04-sudo-event.png` | Événement sudo 5402 (`tail`) |
| `05-rule-and-mitre.png` | Champs MITRE de l'alerte 5710 |

**Résultats observés.**
- Wazuh a détecté des lignes SSH simulées (règle 5710) et les a corrélées (règle 5712, niveau 10).
- Wazuh a collecté une commande `sudo` légitime (règle 5402).

**Limites.**
- Les preuves sont **historiques** et viennent de Lhoussaine : Zineb n'a pas exécuté de test.
- Aucune sortie `wazuh-logtest` n'est disponible.
- Rien ne montre la vérification des réponses automatiques avant le test.
- Les alertes 5710 et 5712 proviennent de deux essais différents.
- Les captures n'indiquent ni l'état actuel de l'agent, ni la configuration actuelle du lab.
- Les captures contiennent le nom de machine `ouzziki-HP`, l'utilisateur `ouzziki` et un chemin de dossier du poste de Lhoussaine ; aucun mot de passe ni clé n'y apparaît.

## 7. Conclusion

Les preuves de Lhoussaine montrent que Wazuh détecte des événements SSH simulés (5710), corrèle des messages répétés (5712, niveau 10) et collecte une commande `sudo` légitime (5402). Ces observations illustrent la détection, mais elles ne décrivent pas une attaque réelle : les journaux SSH sont fictifs et l'activité `sudo` est une consultation de journal. L'interprétation d'une alerte dépend toujours du contexte.

## Sources

- [Wazuh — tester les règles et décodeurs](https://documentation.wazuh.com/current/user-manual/ruleset/testing.html)
- [Wazuh — détection d'une attaque par force brute](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html)
- [Wazuh — configuration d'Active Response](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/how-to-configure.html)

## Contenu du dossier

```text
workshop6-zineb/
├── README.md
└── screenshots/
    ├── 01-ssh-rule-details.png
    ├── 02-ssh-alert-details.png
    ├── 03-ssh-correlation.png
    ├── 04-sudo-event.png
    └── 05-rule-and-mitre.png
```
