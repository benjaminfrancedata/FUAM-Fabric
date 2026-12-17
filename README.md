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

3. Préparez votre environnement
2.1 Créer et autoriser le principal de service
Créez un nouveau principal de service avec un secret client dans l’ID Azure Entra, sans aucune autorisation d’API.
Infos : Activer certaines des permissions de l’API Power BI peut provoquer des erreurs lors de l’exécution ultérieure des pipelines.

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

4. Add credentials to connections
Navigate under Settings to 'Manage connections and gateways' in Fabric
Set the credentials of the connections with the recently created service principal information:
<img width="3511" height="1166" alt="image" src="https://github.com/user-attachments/assets/4d72e1a1-b28d-43a9-97da-9c81f9b7645c" />

Info: These connections are used in FUAM pipelines to retrieve data from REST APIs. If the credentials are incorrect or the secret has expired, the pipeline will fail.

5. Run orchestration Pipeline
Info: The Load_Basic_Package_Sequentially_E2E is the main end-to-end orchestration pipeline of FUAM Basic. It contains/triggers all other sub-pipelines (FUAM modules), which are implemented in the solution. The sub-pipelines download all the required data via APIs and the referenced Notebooks will transform/write the data to the final FUAM_Lakehouse delta tables.

Navigate to your FUAM Workspace
Search for the item 'Load_Basic_Package_Sequentially_E2E'
Open the Load_Basic_Package_Sequentially_E2E pipeline
The Pipeline has different parameters, which are controlling the data load flow:
<img width="2870" height="1935" alt="image" src="https://github.com/user-attachments/assets/30e13fb1-b55b-42ec-bd50-fb3692bb0fae" />

Run the Pipeline once

Error handling:
Make sure that you are signed-in with a User, which has 'Fabric Administrator' rights on the tenant
Make sure that the SP has granted access for the two tenant settings: 'Service Principals can use Fabric APIs' and 'Service Principals can access read-only admin APIs'
Review the credentials of the connections
Set the 'activity_days_in_scope' to 28, whenever the 'Load_Activities' pipeline got an error
Or visit the Remarks to FUAM wiki page.

6. Open FUAM Report
6.1 Refresh semantic model
Navigate to your FUAM Workspace
Search for the item 'FUAM_Basic_PBI_Overview_SM'
Click on 'Refresh' semantic model

6.2 Open PBI report
Navigate to your FUAM Workspace
Search for the item 'FUAM_Basic_Overview_Report'
Open the FUAM_Basic_Overview_Report report
Feel free to explore the report pages 
Error handling: In case of errors like 'Visual can't be rendered', please visit the Remarks to FUAM wiki page.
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

