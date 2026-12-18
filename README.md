**Général**

Cette page décrit comment configurer FUAM Basic étape par étape via Notebook.

Le déploiement de FUAM Basic peut être réalisé avec très peu d’efforts, puisque nous avons essayé d’automizer autant que possible.

**Prérequis**
Un compte utilisateur avec des droits permanents d’entrée Fabric Administrator
Possibilité de créer un principal de service sur votre locataire
Possibilité de créer un espace de travail sur votre tenant
Capacité Power BI ou Fabric
Option d’administration activée « Les utilisateurs peuvent créer des éléments Fabric » pour l’administrateur de l’espace de travail FUAM
Optionnel : Possibilité d’accéder à un Azure Key Vault sur votre locataire

**Processus de déploiement**
Les étapes suivantes doivent être effectuées :

1. Télécharger le bloc-notes
Téléchargez localement le **Deplo_FUAM_items.ipynb** sur votre ordinateur.

2. Préparez votre environnement
**2.1 Créer et autoriser le principal de service**
Créez un nouveau principal de service avec un secret client dans l’ID Azure Entra, sans aucune autorisation d’API.
Il faut que le principal de service aie des droit en lecture sur la souscription pour cela suivre les étapes suivantes:

Créer un rôle custom
<img width="1002" height="381" alt="image" src="https://github.com/user-attachments/assets/9b7cb608-ae86-4f0c-bb03-c5222478a971" />

Ajouter la permission requise

<img width="787" height="72" alt="image" src="https://github.com/user-attachments/assets/16354190-dde1-4b82-96cf-d37488a87292" />


Assigné le rôle au principal de service

<img width="1107" height="259" alt="image" src="https://github.com/user-attachments/assets/8adafa92-c612-40cb-912b-80332838a551" />



Ajoutez le principal du service à un groupe activé pour les deux paramètres d’administration suivants :
Les principaux de service peuvent utiliser les API Fabric
Les principaux de service peuvent accéder aux API d’administrateur en lecture seule
2.2 Créer un espace de travail
Créez un nouvel espace de travail « FUAM » (nom peut être modifié), qui est soutenu par une capacité P ou F

Télécharger le logo Workspace

Ajouter le logo à l’espace de travail FUAM

3. Importer et exécuter un bloc-notes
Importez le bloc-notes Deploy_FUAM_Basic_Gen2.ipynb récemment téléchargé dans votre espace de travail FUAM
<img width="2564" height="711" alt="image" src="https://github.com/user-attachments/assets/99b88a88-4aec-41c2-b27c-788d15fb93f8" />

Exécutez le bloc-notes
<img width="2564" height="711" alt="image" src="https://github.com/user-attachments/assets/eeab8568-4f23-46f1-a93b-6fc8fa44b9b1" />

4. Ajouter des identifiants aux connexions
Naviguez sous Paramètres pour « Gérer les connexions et passerelles » dans Fabric
Définissez les identifiants des connexions avec les informations du principal de service récemment créées :
<img width="3511" height="1166" alt="image" src="https://github.com/user-attachments/assets/4d72e1a1-b28d-43a9-97da-9c81f9b7645c" />


5. Exécuter le pipeline d’orchestration

Navigate to your FUAM Workspace
Accédez à votre espace de travail FUAM
Recherchez l’élément « Load_Basic_Package_Sequentially_E2E »
Ouvrez le pipeline Load_Basic_Package_Sequentially_E2E
<img width="2870" height="1935" alt="image" src="https://github.com/user-attachments/assets/30e13fb1-b55b-42ec-bd50-fb3692bb0fae" />

Run the Pipeline once

6. Ouvrir le rapport FUAM
6.1 Actualiser le modèle sémantique
Accédez à votre espace de travail FUAM
Recherchez l’élément « FUAM_Basic_PBI_Overview_SM »
Cliquez sur le modèle sémantique « Actualiser »

6.2 Open PBI report
Accédez à votre espace de travail FUAM
Recherchez l’élément « FUAM_Basic_Overview_Report »
Ouvrir le rapport FUAM_Basic_Overview_Report
N’hésitez pas à explorer les pages de rapports
<img width="3699" height="1957" alt="image" src="https://github.com/user-attachments/assets/3a988c65-32c6-4a8a-9951-80433ec0f480" />


8. Planifier la pipeline pour la charge quotidienne
Accédez à votre espace de travail FUAM
Recherchez l’élément « Load_Basic_Package_Sequentially_E2E »
Ouvrez le pipeline Load_Basic_Package_Sequentially_E2E
Cliquez sur Exécuter le calendrier >
Configurez le planning 
Félicitations !
Votre solution FUAM Basic est prête à l’emploi.

<img width="2564" height="711" alt="image" src="https://github.com/user-attachments/assets/a6b904a5-7e94-48bd-b4c6-2b2c117f0333" />

