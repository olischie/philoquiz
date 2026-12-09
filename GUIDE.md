# QuizClasse en ligne — guide de mise en route

QuizClasse tient en un seul fichier, `index.html`. Une fois mis en ligne, les participants rejoignent la partie depuis n'importe quel téléphone connecté à internet : Wi-Fi de l'école, eduroam, 4G, peu importe le réseau.

Deux services gratuits font le travail :

- **Firebase** (Google) transmet les réponses entre les téléphones et votre écran ;
- **GitHub Pages** héberge la page pour qu'elle ait une adresse sur internet.

Comptez une vingtaine de minutes la première fois. Ensuite, il n'y a plus rien à configurer.

Les menus de Firebase et de GitHub changent de temps en temps : si un intitulé ne correspond pas exactement, cherchez le plus proche.

---

## 0. Essayer tout de suite, sans rien configurer

Ouvrez `index.html` dans Chrome ou Firefox, puis ajoutez `#animateur` à la fin de l'adresse dans la barre du navigateur et validez. Un bandeau jaune signale le **mode démonstration** : la partie ne fonctionne qu'entre les onglets de ce navigateur. Lancez le quiz d'exemple, ouvrez un deuxième onglet avec la même adresse **sans** `#animateur`, et jouez contre vous-même.

---

## 1. Créer le projet Firebase

1. Allez sur **console.firebase.google.com** et connectez-vous avec votre compte Google.
2. **Créer un projet** (ou « Ajouter un projet »). Nom : `quizclasse`. Vous pouvez désactiver Google Analytics, il ne sert à rien ici.

## 2. Activer la connexion anonyme

Elle permet aux étudiants de jouer sans créer de compte, tout en empêchant chacun de modifier les réponses des autres.

1. Menu de gauche : **Créer › Authentication** (ou « Authentification »), puis **Commencer**.
2. Onglet **Méthode de connexion** : choisissez **Anonyme**, activez-la, enregistrez.

## 3. Créer la base de données

1. Menu de gauche : **Créer › Realtime Database**, puis **Créer une base de données**.
   Attention : choisissez bien **Realtime Database**, pas « Firestore ».
2. Emplacement : **Belgique (europe-west1)**.
3. Mode : **verrouillé**.
4. Une fois la base créée, ouvrez l'onglet **Règles**. Effacez tout ce qui s'y trouve, collez le contenu du fichier `regles-firebase.json` fourni, puis **Publier**.
5. Notez l'adresse affichée en haut de l'onglet **Données**, du type `https://quizclasse-xxxxx-default-rtdb.europe-west1.firebasedatabase.app`.

## 4. Récupérer la configuration

1. Cliquez sur la roue dentée à côté de « Vue d'ensemble du projet » › **Paramètres du projet**.
2. En bas, section **Vos applications** : cliquez sur l'icône **Web** (`</>`). Nom : `quizclasse`. Ne cochez pas Firebase Hosting. **Enregistrer l'application**.
3. Firebase affiche un bloc de code contenant `const firebaseConfig = { … }`. Copiez uniquement ce qui se trouve entre les accolades.
4. Ouvrez `index.html` avec un éditeur de texte (l'éditeur de texte de Linux convient). Vers le début du script, repérez le bloc **CONFIGURATION FIREBASE** et remplacez les lignes commentées par ce que vous avez copié. Le résultat doit ressembler à ceci :

```js
const firebaseConfig = {
  apiKey: "AIzaSy…",
  authDomain: "quizclasse-xxxxx.firebaseapp.com",
  databaseURL: "https://quizclasse-xxxxx-default-rtdb.europe-west1.firebasedatabase.app",
  projectId: "quizclasse-xxxxx",
  storageBucket: "…",
  messagingSenderId: "…",
  appId: "…"
};
```

Si la ligne **databaseURL** manque dans ce que Firebase vous a donné, ajoutez-la vous-même avec l'adresse notée à l'étape 3.5. Sans elle, QuizClasse reste en mode démonstration.

5. Enregistrez le fichier.

Ces informations ne sont pas des mots de passe. Elles sont faites pour être publiées dans une page web ; c'est le fichier de règles qui protège la base.

## 5. Mettre la page en ligne avec GitHub Pages

1. Créez un compte gratuit sur **github.com**.
2. Bouton **New** (nouveau dépôt). Nom : `quizclasse`. Cochez **Public**. **Create repository**.
3. Sur la page du dépôt, cliquez sur le lien **uploading an existing file**, glissez-y `index.html`, puis **Commit changes**.
4. Onglet **Settings › Pages**. Sous « Build and deployment », Source : **Deploy from a branch**, branche **main**, dossier **/ (root)**. **Save**.
5. Après une ou deux minutes, la page est en ligne à l'adresse `https://VOTRE-NOM.github.io/quizclasse/`.

Dernier réglage côté Firebase : **Authentication › Paramètres › Domaines autorisés › Ajouter un domaine**, et ajoutez `VOTRE-NOM.github.io`.

## 6. Utilisation en classe

- **Vous** ouvrez `https://VOTRE-NOM.github.io/quizclasse/#animateur` (à mettre en favori). Le bandeau vert « En ligne » confirme que tout est en place.
- **Les étudiants** scannent le QR code affiché, ou tapent l'adresse sans `#animateur`, puis entrent le PIN et un pseudo.
- Espace ou Entrée pour avancer, F pour le plein écran.
- À la fin, cliquez sur **Télécharger les résultats (CSV)** *avant* **Terminer**. Les résultats ne sont gardés nulle part ailleurs.

Pour modifier la page plus tard, refaites l'étape 5.3 avec le nouveau fichier : il remplace l'ancien.

---

## À savoir

**Vos quiz restent sur votre ordinateur.** Ils sont enregistrés dans le navigateur qui sert à animer, pas sur internet. Si vous changez d'ordinateur ou videz les données du navigateur, ils disparaissent. Le bouton **Sauvegarder tous mes quiz** produit un fichier à garder en lieu sûr, et **Importer** le recharge ailleurs. Les fichiers `.json` sont les mêmes que ceux de la version Linux.

**Ce qui passe par Google.** Pendant la partie, Firebase stocke le PIN, les pseudos, les réponses et les scores, sur des serveurs situés en Belgique si vous avez choisi europe-west1. Les questions avec leurs images ne sont pas envoyées, seulement l'énoncé et les réponses de la question en cours. Tout est effacé quand vous cliquez sur **Terminer et revenir aux quiz**. Si vous fermez l'onglet sans passer par ce bouton, les données de la partie restent dans la base : vous pouvez les supprimer à la main dans Realtime Database › Données. Demandez aux étudiants d'utiliser un pseudo plutôt que leur nom complet.

**Limites de l'offre gratuite.** Le plan gratuit de Firebase (Spark) accepte environ 100 connexions simultanées, soit à peu près 99 participants par partie, ce qui suffit pour une classe ou un auditoire moyen. Il n'y a rien à payer et aucune carte bancaire à fournir.

**Tester seul.** Avec Firebase configuré, deux onglets du même navigateur partagent la même identité anonyme. Pour tester, utilisez votre téléphone ou une fenêtre de navigation privée.

**Anti-triche.** Les règles empêchent un étudiant de modifier son score, de répondre deux fois ou de répondre à la place d'un autre. Les bonnes réponses ne sont envoyées aux téléphones qu'après la fermeture de chaque question. Le temps de réponse est mesuré par les serveurs de Google, pas par le téléphone.

**Si ça ne marche pas.**
- Message « Connexion impossible » : vérifiez que la connexion anonyme est activée (étape 2) et que la ligne `databaseURL` est présente (étape 4).
- Message « Accès refusé par Firebase » : les règles de l'étape 3.4 n'ont pas été publiées.
- Bandeau jaune alors que vous avez tout configuré : le fichier en ligne est peut-être encore l'ancien. Attendez une minute et rechargez la page.
