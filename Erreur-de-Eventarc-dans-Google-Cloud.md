Cette erreur se produit car le projet utilise des fonctions (Cloud functions) 2ieme génération.

Procédure à suivre :

## Vérifier le rôle de l'Eventarc Service Agent

Accédez à la console Google Cloud (https://console.cloud.google.com/iam-admin/iam?referrer=search&authuser=1&project=VOTRE_PROJECT_ID).

Ouvrez la section IAM & Admin dans le menu de navigation.

![CleanShot 2024-07-11 at 17 55 38](https://github.com/bynicodevelop/seo-ai/assets/32275195/315f73dc-b316-4c47-8314-0253a2e7b22e)

Pour tout afficher tous les rôle cochez sur : "Inclure les attributions de rôles fournies par Google"

![CleanShot 2024-07-11 at 17 56 52](https://github.com/bynicodevelop/seo-ai/assets/32275195/aed35f1f-1994-4534-b0bb-cf8f04b454f2)

Cherchez : "Eventarc Service Agent" et cliquez sur l'édition (crayon)

Veillez a ajouter les rôles : 

![CleanShot 2024-07-11 at 17 24 10](https://github.com/bynicodevelop/seo-ai/assets/32275195/e14e62cf-5fe4-4305-9527-a2326fb70ae8)


