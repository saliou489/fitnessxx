# Fitnessxx

Application de gestion d'une salle de sport à Dakar. Interface en français.

## Technique
- Un seul fichier : `index.html` (HTML, CSS, JavaScript, sans dépendance ni build).
- Données dans `localStorage`, clé `fitnessxx-v1`.
- Lancer : ouvrir `index.html` dans un navigateur.

## Périmètre V1
- Inclus : membres, abonnements, relances WhatsApp, paiements, recettes.
- Exclu : planning, coachs, backend, base de données, comptes utilisateurs.

## Données
- `members` : id, name, phone, plan, expiry (`AAAA-MM-JJ` ou `null`)
- `payments` : id, memberId, name, plan, method, amount, date, previous,
  previousPlan (absent des anciens paiements)
- `demo` : vrai tant que les données de démo sont affichées

## Règles métier
- Formules : mensuel 15 000 FCFA (1 mois), trimestriel 40 000 (3), annuel 150 000 (12).
- Moyens de paiement : Wave, Orange Money, Espèces.
- Le statut est calculé depuis `expiry`, jamais saisi : en attente (`null`),
  expiré (date passée), expire bientôt (0 à 7 jours), actif (plus de 7 jours).
- Renouveler part de l'expiration si elle n'est pas passée, sinon d'aujourd'hui.
- Tout renouvellement crée un paiement.
- Seul le dernier paiement d'un membre est annulable ; `previous` restaure l'expiration,
  `previousPlan` la formule.
- Ajouter un vrai membre retire la démo ; « Repartir de zéro » n'efface que la démo.
- Supprimer un membre garde ses paiements.
- Modifier un membre : nom et téléphone. Le nom est aussi corrigé dans ses paiements.
- Numéro invalide ou déjà pris : l'appli prévient, mais on peut enregistrer.
- WhatsApp : le message est prérempli, l'envoi reste manuel.
- Relances triées : expirés, puis bientôt expirés, puis en attente.

## Affichage
- Jusqu'à 1000 px de large, chaque ligne de tableau devient une fiche. Toute nouvelle
  cellule a besoin d'un `data-label` (ou de la classe `title` ou `actions`).
- Sur téléphone : boutons de 44 px de haut au moins, champs en 16 px.

## Contraintes
- Le dépôt est public : aucune vraie donnée de membre, aucune clé, aucune sauvegarde JSON.
- Les anciennes données et sauvegardes doivent rester lisibles (voir `valid()`).
- Appeler `refresh()` avant toute modification : un autre onglet a pu enregistrer.
- Échapper avec `esc()` tout texte saisi ou importé avant de l'afficher.
- Dates en heure locale (`iso()`, `toDate()`), pas `toISOString()`.

## Manques connus
- Non testés : envoi WhatsApp réel, vrai téléphone, Safari et Firefox.
- Pas de tests automatiques dans le dépôt.

## Façon de travailler
- Répondre en français simple, avec des phrases courtes.
- Proposer un plan et attendre l'accord avant de modifier.
- Une étape à la fois ; continuer quand l'utilisateur dit « suivant ».
- Tester avant d'annoncer que c'est fini, et dire ce qui n'a pas été testé.
- Mettre à jour le README et ce fichier si le comportement change.
