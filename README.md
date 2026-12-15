# Vivre mieux ensemble 🌈

Une petite application familiale, en un seul fichier `index.html`, pour mieux vivre ensemble à la maison.

## Ce qu'elle contient

- 🏠 **Accueil** : la journée de chacun, la photo de famille, le prochain rendez-vous.
- ⭐ **Tableau du comportement** pour chaque enfant : étoiles ou points à gagner, récompenses à échanger, pénalités, contrat écrans (temps par jour, jours de jeux vidéo).
- ✅ **Tâches de la maison** : qui fait quoi, quel jour.
- 📅 **Agenda** de la famille.
- 💖 **Ensemble** : mercis, charte de famille, activités sans écran, roulette du dessin animé du soir et roulette du resto.
- 🔐 **Espace parent**, protégé par un code : tout se modifie ici (prénoms, listes, points, photo…).

## Utilisation

Ouvrez la page en ligne, ou le fichier `index.html` dans un navigateur.
Au premier passage dans l'Espace parent, l'application demande de **choisir un code parent**.
Renommez ensuite « Enfant 1 », « Enfant 2 » et « Bébé » dans *Espace parent › La famille*.

## Où sont les données ?

Les données sont enregistrées dans le navigateur **et** synchronisées en direct via Firebase (Firestore) entre les téléphones de la famille.

1. Sur un premier téléphone : *Espace parent › Téléphones de la famille › Créer l'espace partagé*.
2. Envoyez le **lien d'invitation** aux autres téléphones de la famille et ouvrez-le une fois sur chacun.
3. Tout se met ensuite à jour automatiquement (même hors connexion, la synchro reprend au retour du réseau).

Le lien contient une clé secrète : ne le donnez qu'à la famille. Le code parent est le même sur tous les téléphones.
Les règles Firestore n'autorisent que la lecture et l'écriture d'une famille dont on connaît la clé (pas de liste).

Les dates de vacances scolaires (zone B) et les jours fériés sont ceux de 2026-2027.
