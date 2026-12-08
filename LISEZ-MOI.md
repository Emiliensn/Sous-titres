# Kit sous-titres pour Genially

Ce kit ajoute à Genially un **lecteur audio avec sous-titres synchronisés et transcription**.

Contenu du dossier :

| Fichier | À quoi il sert |
|---|---|
| `lecteur.html` | Le lecteur qu'on insère dans Genially |
| `synchro.html` | L'outil pour créer les sous-titres en écoutant la voix off |
| `index.html` | Une page d'accueil avec des liens vers les deux outils |
| `audios/` | Le dossier où ranger les voix off (.mp3) et leurs sous-titres (.vtt) |

---

## Partie 1 : mettre le kit en ligne (une seule fois)

Le lecteur doit être hébergé sur Internet pour que Genially puisse l'afficher. On utilise **GitHub Pages**, qui est gratuit. Pas besoin de taper de commande, tout se fait dans le navigateur.

> ⚠️ **À vérifier avant :** sur un compte GitHub gratuit, les fichiers mis en ligne sont **publics**. N'importe qui ayant le lien peut écouter les audios. Pour des contenus internes Harmonie Mutuelle, demande l'accord de ton responsable ou de la DSI.

### 1. Créer un compte GitHub
1. Va sur **github.com**.
2. Clique sur **Sign up** et suis les étapes.
3. Note ton **nom d'utilisateur** : on l'appellera `PSEUDO` dans la suite.

### 2. Créer le dépôt (le « dossier en ligne »)
1. Une fois connecté, clique sur le **+** en haut à droite, puis **New repository**.
2. Dans **Repository name**, tape : `sous-titres`
3. Coche **Public**.
4. Coche **Add a README file**.
5. Clique sur le bouton vert **Create repository**.

### 3. Envoyer les fichiers
1. Dans ton dépôt, clique sur **Add file**, puis **Upload files**.
2. Ouvre le dossier du kit sur ton ordinateur.
3. Sélectionne **tout son contenu** (`lecteur.html`, `synchro.html`, `index.html`, `LISEZ-MOI.md` et le dossier `audios`) et fais-le glisser dans la page GitHub.
4. Attends que les fichiers apparaissent dans la liste.
5. En bas, clique sur le bouton vert **Commit changes**.

### 4. Activer la mise en ligne
1. Dans ton dépôt, clique sur **Settings** (l'onglet avec une roue dentée).
2. Dans le menu de gauche, clique sur **Pages**.
3. Sous **Branch**, choisis **main**, laisse **/ (root)**, puis clique sur **Save**.
4. Attends 1 à 2 minutes, puis recharge la page. Une adresse apparaît en haut :
   `https://PSEUDO.github.io/sous-titres/`

### 5. Tester
Ouvre `https://PSEUDO.github.io/sous-titres/` et clique sur **Voir le lecteur d'exemple**. Tu dois entendre trois bips, et un sous-titre s'affiche à chaque bip.

---

## Partie 2 : pour chaque voix off

### 1. Préparer le fichier audio
- Exporte ta voix off en **.mp3**.
- Donne-lui un nom **sans espace, sans accent, sans majuscule**, par exemple `page1.mp3`.

### 2. Créer les sous-titres
1. Ouvre `https://PSEUDO.github.io/sous-titres/synchro.html`. Tu peux aussi ouvrir directement le fichier `synchro.html` sur ton ordinateur.
2. **Étape 1** : choisis ton fichier `page1.mp3`.
3. **Étape 2** : colle le texte de ta voix off, puis clique sur **Découper en phrases**. Corrige si besoin : une ligne = un sous-titre.
4. **Étape 3** : clique sur **Démarrer**. Puis, à chaque début de phrase, clique sur le bouton vert ou appuie sur **Entrée**.
5. **Étape 4** : clique sur **Tout relire** pour vérifier. Corrige un temps si un sous-titre arrive trop tôt ou trop tard.
6. **Étape 5** : clique sur **Télécharger**. Tu obtiens `page1.vtt`.

### 3. Mettre l'audio et les sous-titres en ligne
1. Sur GitHub, ouvre le dossier **audios** de ton dépôt.
2. Clique sur **Add file**, puis **Upload files**.
3. Fais glisser `page1.mp3` et `page1.vtt`.
4. Clique sur **Commit changes**, puis attends environ 1 minute.

### 4. Insérer le lecteur dans Genially
1. Dans Genially, va dans **Insérer**, puis **Autres**. Selon la version, l'option peut s'appeler **Intégrer**.
2. Colle ce code en remplaçant `PSEUDO` et `page1` :

```html
<iframe src="https://PSEUDO.github.io/sous-titres/lecteur.html?audio=audios/page1.mp3&vtt=audios/page1.vtt"
  title="Voix off de la page 1" width="100%" height="380" style="border:0"></iframe>
```

3. Redimensionne le cadre sur ta page. Prévois assez de hauteur pour la transcription quand elle est ouverte.
4. Vérifie en **mode aperçu** : la lecture, les sous-titres et la transcription.

---

## Réglages possibles (à ajouter dans l'adresse)

On ajoute chaque réglage à la fin de l'adresse du lecteur, avec un `&` :

| Réglage | Exemple | Effet |
|---|---|---|
| `couleur` | `&couleur=c0392b` | Couleur des boutons (code couleur sans le #) |
| `st` | `&st=non` | Sous-titres masqués au départ (l'apprenant peut les activer) |
| `titre` | `&titre=Voix off page 1` | Nom du lecteur annoncé par les lecteurs d'écran |

Exemple complet :
`lecteur.html?audio=audios/page1.mp3&vtt=audios/page1.vtt&couleur=c0392b&titre=Page 1`

---

## Accessibilité (RGAA)

Ce que le lecteur prend déjà en charge :
- tous les boutons marchent au clavier (Tab, Entrée, Espace) avec un contour visible ;
- il ne démarre jamais tout seul ;
- la **transcription** est générée automatiquement à partir du fichier .vtt, donc les deux restent toujours identiques ;
- les sous-titres ne sont pas lus par les lecteurs d'écran, pour ne pas faire doublon avec la voix off. Ces utilisateurs ont la transcription.

Ce qui reste de ton côté :
- relire les sous-titres : un texte fidèle et complet, en ajoutant les sons importants s'il y en a, par exemple `[musique]` ;
- tester le Genially complet au clavier et avec NVDA.

---

## En cas de problème

| Ce que tu vois | Solution |
|---|---|
| « Aucun fichier audio indiqué » | L'adresse est incomplète : vérifie `?audio=...&vtt=...` |
| « introuvable » | Le nom du fichier dans l'adresse ne correspond pas exactement au nom sur GitHub (majuscules, accents, `.mp3`) |
| Page blanche ou erreur 404 juste après un envoi | GitHub met à jour le site en 1 à 2 minutes : patiente, puis recharge |
| Rien ne s'affiche dans Genially | Vérifie que ton offre Genially autorise l'insertion de code. Sinon, essaie de coller seulement l'adresse (sans le code `<iframe>`) |
