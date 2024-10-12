- Cloner le projet sur votre PC
- Copier le fichier "doc/.env_example" à la racine et le renommer en ".env"
- Ajouter les informations de connexion à la base de données dans le fichier ".env" : https://www.mongodb.com/fr-fr
- Lancer "npm install" puis "npm update"
- Puis démarrer le serveur avec "node app.js"

Normalement, la requête "localhost:4000/status" vous renvoie bien {"Status": Running"}