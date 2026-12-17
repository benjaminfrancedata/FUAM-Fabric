Général
Cette page décrit comment configurer FUAM Basic étape par étape via Notebook.

Le déploiement de FUAM Basic peut être réalisé avec très peu d’efforts, puisque nous avons essayé d’automizer autant que possible. image

Prérequis
Un compte utilisateur avec des droits permanents d’entrée Fabric Administrator
Possibilité de créer un principal de service sur votre locataire
Possibilité de créer un espace de travail sur votre tenant
Capacité Power BI ou Fabric
Option d’administration activée « Les utilisateurs peuvent créer des éléments Fabric » pour l’administrateur de l’espace de travail FUAM
Optionnel : Possibilité d’accéder à un Azure Key Vault sur votre locataire

Processus de déploiement (Gen2)
Les étapes suivantes doivent être effectuées :

1. Télécharger le bloc-notes
Téléchargez localement le Deploy_FUAM_Basic_Gen2.ipynb sur votre ordinateur.
2. Préparez votre environnement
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



Exécutez le bloc-notes



Infos : Le bloc-notes créera automatiquement deux nouvelles connexions cloud (sans identifiants) :

Connexion 1	Connexion 2
Nom de la connexion	pbi-service-api admin	Fabric-service-API admin
Type de connexion	Web v2	Web v2
Base Url	https://api.powerbi.com/v1.0/myorg/admin	https://api.fabric.microsoft.com/v1/admin
URL d’audience de jetons	https://analysis.windows.net/powerbi/api	https://api.fabric.microsoft.com
Authentification	Directeur de service	Directeur de service
Error handling: In case of an error, you'll be able to run the notebook again. It has an update mechanism, which will act as an item update.

4. Add credentials to connections
Navigate under Settings to 'Manage connections and gateways' in Fabric

Set the credentials of the connections with the recently created service principal information:



Info: These connections are used in FUAM pipelines to retrieve data from REST APIs. If the credentials are incorrect or the secret has expired, the pipeline will fail.

5. Run orchestration Pipeline
Info: The Load_Basic_Package_Sequentially_E2E is the main end-to-end orchestration pipeline of FUAM Basic. It contains/triggers all other sub-pipelines (FUAM modules), which are implemented in the solution. The sub-pipelines download all the required data via APIs and the referenced Notebooks will transform/write the data to the final FUAM_Lakehouse delta tables.

Navigate to your FUAM Workspace
Search for the item 'Load_Basic_Package_Sequentially_E2E'
Open the Load_Basic_Package_Sequentially_E2E pipeline
The Pipeline has different parameters, which are controlling the data load flow:

Parameter Name	Description	Allowed values
has_tenant_domains	If true, the tenant inventory is enriched with domain information. Use it only, if domains are in use at your tenant. Default is false	true or false
extract_powerbi_artifacts_only	If true, the tenant inventory contains only semantic models, dataflows, datamarts, reports, dashboard and apps. If false the pipeline extracts Power BI and Fabric items. Currently, first-party workloads are supported only. Default is false	true or false
activity_days_in_scope	It defines how many days in the past the activity must be retrieved from the API. Recommended to use 30 for the initial load and change the value to 2 for daily load.	range between 1 and 30
display_data	If true, the notebooks will display more information about each relevant step at runtime. This is useful for debugging. Default is false	true or false
optional_keyvault_name	Optional: If you have configured a key vault, enter the name of the key vault. Otherwise, simply leave this field blank. In this case, the Load_Inventory module will use the Notebook owner's identity.	empty or string
optional_keyvault_sp_tenantId_secret_name	Optional: If you have configured a key vault and its secretes, enter the name of the tenantId secret name. Otherwise, simply leave this field blank. In this case, the Load_Inventory module will use the Notebook owner's identity.	empty or string
optional_keyvault_sp_clientId_secret_name	Optional: If you have configured a key vault and its secretes, enter the name of the clientId secret name. Otherwise, simply leave this field blank. In this case, the Load_Inventory module will use the Notebook owner's identity.	empty or string
optional_keyvault_sp_secret_secret_name	Optional: If you have configured a key vault and its secretes, enter the name of the service principal's secret secret name. Otherwise, simply leave this field blank. In this case, the Load_Inventory module will use the Notebook owner's identity.	empty or string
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

7. Planifier la pipeline pour la charge quotidienne
Accédez à votre espace de travail FUAM
Recherchez l’élément « Load_Basic_Package_Sequentially_E2E »
Ouvrez le pipeline Load_Basic_Package_Sequentially_E2E
Cliquez sur Exécuter le calendrier >
Configurez le planning 
Félicitations !
Votre solution FUAM Basic est prête à l’emploi.

<img width="2564" height="711" alt="image" src="https://github.com/user-attachments/assets/a6b904a5-7e94-48bd-b4c6-2b2c117f0333" />

