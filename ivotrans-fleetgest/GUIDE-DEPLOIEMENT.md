# Mise en ligne d’IVOTRANS FleetGest

## A. Firebase (console.firebase.google.com)
1. Projet déjà créé : `ivotrans-8f169`. Ne réutilisez pas le projet SOCOB : les données doivent rester séparées.
2. **Authentication** → Commencer → Méthode de connexion → **E-mail/Mot de passe** → Activer → Enregistrer.
3. Authentication → **Users** → **Add user** : créez un compte pour chaque personne autorisée.
4. **Obligatoire** : Authentication → **Settings** → **User actions** → décochez **Enable create (sign-up)** → Enregistrer.
   Sans cela, n’importe qui peut s’inscrire et voir toutes les données. Le bouton « Inscription » reste visible mais affichera une erreur.
5. **Firestore Database** → Créer une base de données → `europe-west9 (Paris)` → mode production.
6. Firestore → **Règles** : remplacez tout par le contenu du fichier `firestore.rules` → **Publier**.
7. **Storage** (photos et documents) : ce service exige le forfait **Blaze** (carte bancaire, facturation à l’usage). Activez-le seulement si vous l’acceptez, puis collez `storage.rules` dans l’onglet **Règles** → Publier.
8. Roue dentée → **Paramètres du projet** → Vos applications → icône **</>** → enregistrez l’application et gardez la page ouverte : elle affiche les 6 valeurs de configuration.

## B. GitHub (github.com)
1. **New repository** → nom `ivotransfleetgest` → **Private** → Create.
2. Décompressez le ZIP sur votre ordinateur.
3. Cliquez sur **uploading an existing file**, glissez tout le **contenu** du dossier décompressé, puis **Commit changes**.

## C. Vercel (vercel.com)
1. **Add New → Project** → importez `ivotransfleetgest`. Gardez ce nom : l’application l’affiche à partir de l’adresse du site.
2. Dans **Environment Variables**, ajoutez les 6 variables de `.env.example` :

| Variable | Valeur Firebase |
|---|---|
| VITE_FIREBASE_API_KEY | apiKey |
| VITE_FIREBASE_AUTH_DOMAIN | authDomain |
| VITE_FIREBASE_PROJECT_ID | projectId |
| VITE_FIREBASE_STORAGE_BUCKET | storageBucket |
| VITE_FIREBASE_MESSAGING_SENDER_ID | messagingSenderId |
| VITE_FIREBASE_APP_ID | appId |

Copiez les valeurs sans guillemets ni virgules.

3. Cliquez sur **Deploy**.

## D. Vérification
Connectez-vous avec un compte créé à l’étape A3, vérifiez le nom et le logo IVOTRANS, puis ajoutez un véhicule d’essai.
