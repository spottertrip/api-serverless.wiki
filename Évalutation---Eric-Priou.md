`Groupe 4`
`Antoine Masselot`

## Pile Applicative:

#### Langage:
- node.js
- TypeScript: Surcouche à JavaScript, ajout d’un système de type, permet d’assurer une meilleure maintenabilité ainsi qu’une passation de connaissance plus intéressante (code auto-documenté grâce aux types).

#### Runtime/Hébergement:
- AWS Lambda: Runtime, produit de Function As A Service Amazon
- Serverless Framework: Permet de déployer tout un projet de Fonction As A Service en une seule commande, sur le cloud de notre choix (GCP, AWS, Azure…).

#### Base de données:
- AWS DynamoDB (NoSQL): DynamoDB émet des évènements qui permettent de déclencher des fonctions Lambda, par exemple: Lorsqu’un nouveau document User est crée, une fonction qui envoie un e-mail de confirmation est déclenchée

#### Tests:
- Jest

#### Intégration/Déploiement Continue:
- CircleCI



## Liens vers le projets

Repository Github de l’API:
https://github.com/spottertrip/api-serverless


Live Documentation des endpoints:
http://51.158.103.2/

Schéma de la Base de Données:
https://github.com/spottertrip/api-serverless/wiki/Database-Architecture


Lien vers le projet déployé (Voir les endpoints dans la doc au-dessus):
https://zi2xbgt2s3.execute-api.eu-west-1.amazonaws.com/staging