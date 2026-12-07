# Workshop 6 — Plateforme Wazuh et agent

**Membre :** Lhoussaine  
**Rôle :** plateforme, services Docker et agent partagé  
**Périmètre :** ce document couvre la plateforme et l’agent. La détection des menaces et l’analyse des CVE sont documentées séparément par les autres membres.

## 1. Objectif

Présenter l’installation Wazuh existante du laboratoire, identifier ses composants et documenter la connexion d’un agent Linux partagé. L’équipe utilise un seul lab sur l’ordinateur Linux de Lhoussaine : les autres membres suivent par partage d’écran et le propriétaire exécute les commandes.

## 2. Architecture

```text
Journaux et inventaire Linux
            ↓
Agent Wazuh : cible-ssh-01
            ↓
Wazuh manager : collecte, décodage et règles
            ↓
Wazuh indexer : stockage et recherche
            ↓
Wazuh dashboard : consultation et analyse
```

- **Manager :** reçoit et analyse les données des agents.
- **Indexer :** stocke et permet de rechercher les données indexées.
- **Dashboard :** fournit l’interface de consultation.
- **Agent :** collecte les informations sur la machine supervisée et les transmet au manager.

## 3. Environnement du laboratoire

L’installation utilisée est le déploiement Wazuh Docker *single-node* existant, sous Docker Desktop pour Linux. Le projet Compose s’appelle `wazuh-solo` et l’agent partagé `cible-ssh-01`. Aucune VM VirtualBox distincte n’a été créée pour ce travail ; Docker Desktop peut toutefois utiliser une machine virtuelle en interne.

Lors d’une vérification antérieure, la machine supervisée utilisait Ubuntu 26.04.1 LTS, les composants centraux Wazuh 4.14.11 et l’agent Wazuh 4.14.10. **Ces versions sont historiques : il faut les revérifier si l’environnement a changé.** Le dashboard de ce lab était accessible localement à `https://localhost:8443` depuis l’ordinateur qui héberge le lab.

## 4. Vérification des services Docker

La capture suivante montre les trois conteneurs du projet `wazuh-solo` dans Docker Desktop, avec un indicateur vert au moment de la capture. Les conteneurs venaient de démarrer ; le pourcentage CPU est une mesure ponctuelle et ne permet pas de conclure à une consommation durable. Un conteneur en cours d’exécution ne garantit pas à lui seul que le service est entièrement prêt.

![Conteneurs Wazuh dans Docker Desktop](screenshots/01-docker-services.png)

Depuis le dossier de l’installation existante, la commande suivante permet de vérifier l’état actuel des services :

```bash
cd ~/wazuh-solo-workshop/wazuh-docker/single-node
docker compose -p wazuh-solo ps
```

## 5. Dashboard et agent partagé

La capture suivante, réalisée lors d’une séance précédente, montre le dashboard Threat Hunting accessible. Elle n’établit pas son état actuel :

![Dashboard Wazuh — capture historique](screenshots/02-wazuh-dashboard.png)

Lors de cette séance précédente, l’agent `cible-ssh-01` apparaissait actif. La capture atteste de son état **au moment de sa réalisation**, pas nécessairement aujourd’hui :

![Agent actif — capture historique](screenshots/03-agent-active.png)

La vue générale présente les informations de l’agent. La publication du nom d’hôte et du numéro de série partiel visibles sur cette capture a été acceptée par le propriétaire :

![Vue générale de l’agent — capture historique](screenshots/04-agent-overview.png)

Pour vérifier l’état actuel depuis le manager, si Docker et le conteneur sont disponibles :

```bash
docker exec wazuh-solo-wazuh.manager-1 /var/ossec/bin/agent_control -lc
```

## 6. Ressources et précautions

Le stockage de l’hôte a déjà été presque plein ; son espace libre actuel doit être vérifié avant de démarrer ou de poursuivre le lab. Il n’est pas nécessaire de publier une capture de ce contrôle :

```bash
df -h /
```

Si l’espace est insuffisant ou diminue rapidement, arrêter l’activité et examiner la situation avec le propriétaire. Le démarrage de Docker Desktop peut relancer automatiquement des conteneurs existants. Ne pas supprimer les volumes, clés, données ou fichiers Docker, ni exécuter de nettoyage destructif sans examen et autorisation. Les éventuelles sauvegardes Compose peuvent contenir des secrets et ne doivent pas être publiées.

Les captures sont revues avant publication ; aucun mot de passe ou clé ne doit figurer dans le dépôt.

## 7. Conclusion

Les preuves présentées montrent les composants Docker et documentent une séance antérieure pendant laquelle le dashboard et l’agent étaient accessibles. L’état actuel, les versions et les ressources doivent être confirmés lors d’une nouvelle séance. La détection SSH et l’étude CVE relèvent des contributions séparées de Zineb et Hasna.

## Référence

- [Déploiement Wazuh avec Docker](https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html)
