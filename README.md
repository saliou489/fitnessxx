# Fitnessxx

Petite application de gestion de salle de sport (HTML, CSS, JavaScript, sans dépendance).

## Fonctions
- Membres et abonnements (mensuel, trimestriel, annuel)
- Modification du nom et du téléphone d'un membre
- Statut calculé à partir de la date d'expiration
- Relances WhatsApp avec message prérempli, les plus urgentes en premier
- Paiements (Wave, Orange Money, Espèces) et recettes par mois
- Sauvegarde et restauration en JSON
- Affichage adapté au téléphone, à la tablette et à l'ordinateur

## Lancer
Ouvrir `index.html` dans un navigateur.
Des données de démo s'affichent. Elles disparaissent quand on ajoute un premier vrai membre.

## Limites
Les données sont stockées dans le navigateur (localStorage) : un seul appareil, pas de compte ni de mot de passe.
L'envoi WhatsApp reste manuel : l'application prépare le message, l'utilisateur appuie sur Envoyer.
Faire une sauvegarde régulièrement (écran Paiements) : vider les données du navigateur efface tout.
Ne jamais ajouter de sauvegarde contenant de vraies données dans ce dépôt.
