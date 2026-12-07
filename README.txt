SECRET SANTA LIVE — installation
1. Installer Node.js 18 ou plus récent sur un ordinateur ou serveur.
2. Dans ce dossier, lancer npm start. Ouvrir http://localhost:3000.
3. Pour accès à distance, héberger ce serveur Node sur un service avec HTTPS et stockage persistant (ou utiliser un serveur personnel avec accès HTTPS). Le port est configurable via PORT. DATA_FILE doit pointer vers un fichier sur le disque persistant. Un seul processus serveur doit fonctionner.
4. Partager l'adresse HTTPS dans Messenger. Chacun choisit son prénom. Kevin lance quand les cinq sont présents. Les présences expirent après 12 secondes sans signal; garder la page ouverte au premier plan.
Le tirage est sauvegardé dans draw.json, sans bouton de remise à zéro. Pour un essai séparé, lancer une autre instance avec un DATA_FILE différent. Les résultats sont publics pour les personnes ayant le lien. Les prénoms ne sont pas authentifiés : utiliser uniquement avec le groupe de confiance. Le menu de partage dépend du téléphone; le bouton copier fonctionne en alternative.
