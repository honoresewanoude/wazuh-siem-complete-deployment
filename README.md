# Déploiement complet d'un SIEM Wazuh

##  Objectifs du projet
- Installer un Wazuh Manager
- Ajouter des agents Windows & Linux
- Configurer Sysmon pour l’analyse HIDS
- Créer des règles Wazuh personnalisées
- Construire un Dashboard d’analyse
- Détecter brute-force, Kerberos abuse, anomalies Windows/Linux

##  Architecture
 Wazuh Manager (Ubuntu)  
 Agents Windows 10 / Server 2019  
 Agents Linux (Ubuntu)  
 Sysmon + Wazuh HIDS  
 Tableau de bord Kibana / OpenSearch

##  Installation & Configuration
- Installation du Manager
- Ajout agents
- Détection brute force
- Détection Kerberos (Kerberoasting patterns)
- Monitoring Sysmon

##  Règles personnalisées
- Détection d'exécution PowerShell suspecte
- Scénario : brute-force RDP
- Scénario : Kerberos – énumérations, échecs anormaux

##  Résultats
- Alertes générées
- Dashboards
- Corrélation des événements
