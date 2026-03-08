# 02 — Environnement de Développement

> **Niveau :** Débutant  
> **Durée estimée :** 1h30  
> **Prérequis :** Section 01

---

## Table des matières

1. [Le navigateur Web comme environnement de développement](#1-le-navigateur-web)
2. [Les outils développeur du navigateur](#2-les-outils-développeur-du-navigateur)
3. [VS Code — L'éditeur recommandé](#3-vs-code--léditeur-recommandé)
4. [Node.js — JavaScript hors du navigateur](#4-nodejs--javascript-hors-du-navigateur)
5. [Votre premier projet structuré](#5-votre-premier-projet-structuré)
6. [Exercices de configuration](#6-exercices)

---

## 1. Le navigateur Web

### Pourquoi le navigateur est votre meilleur ami

Le navigateur web est l'environnement d'exécution naturel de JavaScript. Vous avez déjà un environnement JavaScript complet installé sur votre ordinateur — il s'appelle Chrome, Firefox, ou Edge !

**Navigateurs recommandés pour le développement :**

| Navigateur | Moteur JS | Recommandation |
|------------|-----------|----------------|
| [Google Chrome](https://www.google.com/chrome/) | V8 | ⭐⭐⭐⭐⭐ Meilleur DevTools |
| [Mozilla Firefox](https://www.mozilla.org/fr/firefox/) | SpiderMonkey | ⭐⭐⭐⭐⭐ Excellent pour CSS |
| [Microsoft Edge](https://www.microsoft.com/fr-fr/edge) | V8 | ⭐⭐⭐⭐ Très bon |
| Safari | JavaScriptCore | ⭐⭐⭐ Bon, mais macOS uniquement |

### Tester JavaScript directement dans le navigateur

Ouvrez Chrome → Cliquez droit sur la page → "Inspecter" → Onglet "Console"

```javascript
// Exemples à taper directement dans la console du navigateur :

// Calcul simple
2 + 2
// Résultat : 4

// Chaîne de caractères
"Bonjour" + " " + "monde"
// Résultat : "Bonjour monde"

// Variables
let x = 10;
let y = 20;
x + y
// Résultat : 30

// Utiliser des fonctions du navigateur
alert("Je suis une alerte !");
// Affiche une boîte de dialogue

// Accéder au document HTML
document.title
// Affiche le titre de la page actuelle

// Modifier le fond de la page
document.body.style.backgroundColor = "lightblue";
// La page devient bleue !

// Revenir à la normale
document.body.style.backgroundColor = "";
```

---

## 2. Les outils développeur du navigateur

### Ouvrir les DevTools

| Navigateur | Raccourci clavier |
|------------|-------------------|
| Chrome / Edge | `F12` ou `Ctrl+Shift+I` (Windows) / `Cmd+Option+I` (Mac) |
| Firefox | `F12` ou `Ctrl+Shift+I` |

### Les onglets essentiels des DevTools

#### L'onglet "Console"

La **console** est votre interface principale pour tester du JavaScript. Vous pouvez :
- Exécuter du code JavaScript en temps réel
- Voir les messages `console.log()` de vos scripts
- Voir les erreurs et avertissements

```javascript
// Types de messages de console
console.log("Message normal");           // Texte blanc/gris
console.info("Information");             // Texte avec icône info
console.warn("Avertissement !");         // Texte jaune
console.error("Erreur grave !");         // Texte rouge
console.table([{nom: "Alice", age: 30}]); // Affiche un tableau formaté
console.group("Groupe de messages");
  console.log("Message 1");
  console.log("Message 2");
console.groupEnd();

// Mesurer le temps d'exécution
console.time("monTest");
for (let i = 0; i < 1000000; i++) {} // Boucle d'un million d'itérations
console.timeEnd("monTest"); // Affiche le temps écoulé
```

#### L'onglet "Sources"

Permet de voir et déboguer vos fichiers JavaScript :
- Voir le code source de vos fichiers
- Ajouter des **breakpoints** (points d'arrêt)
- Exécuter le code ligne par ligne (pas à pas)

**Comment utiliser un breakpoint :**
1. Allez dans l'onglet "Sources"
2. Cliquez sur votre fichier `.js`
3. Cliquez sur le numéro d'une ligne pour ajouter un breakpoint
4. Rechargez la page — l'exécution s'arrête à cette ligne
5. Utilisez les boutons pour avancer (F10 = pas à pas)

#### L'onglet "Network"

Montre toutes les requêtes réseau de votre page (très utile pour les API).

#### L'onglet "Elements"

Montre la structure HTML et les styles CSS de votre page. Vous pouvez les modifier en direct !

---

## 3. VS Code — L'éditeur recommandé

### Pourquoi VS Code ?

**Visual Studio Code** est gratuit, open-source, et est devenu l'éditeur de code le plus populaire au monde pour le développement JavaScript.

**Télécharger VS Code :** [code.visualstudio.com](https://code.visualstudio.com/)

### Extensions indispensables pour JavaScript

Installez ces extensions depuis le panneau Extensions de VS Code (`Ctrl+Shift+X`) :

```
Extensions recommandées :

1. ESLint
   → Détecte les erreurs et problèmes de style dans votre code
   → Identifiant : dbaeumer.vscode-eslint

2. Prettier - Code formatter
   → Formate automatiquement votre code pour le rendre propre
   → Identifiant : esbenp.prettier-vscode

3. JavaScript (ES6) code snippets
   → Raccourcis pour écrire du code JS plus vite
   → Identifiant : xabikos.JavaScriptSnippets

4. Live Server
   → Lance un serveur local avec rechargement automatique
   → Identifiant : ritwickdey.LiveServer

5. GitLens
   → Intégration Git avancée
   → Identifiant : eamodio.gitlens

6. Auto Rename Tag
   → Renomme automatiquement les balises HTML fermantes
   → Identifiant : formulahendry.auto-rename-tag

7. Path Intellisense
   → Autocomplétion des chemins de fichiers
   → Identifiant : christian-kohler.path-intellisense
```

### Raccourcis VS Code essentiels

| Action | Windows/Linux | Mac |
|--------|--------------|-----|
| Ouvrir le terminal | `Ctrl+`` ` | `Cmd+`` ` |
| Commande palette | `Ctrl+Shift+P` | `Cmd+Shift+P` |
| Formater le code | `Shift+Alt+F` | `Shift+Option+F` |
| Dupliquer une ligne | `Shift+Alt+↓` | `Shift+Option+↓` |
| Supprimer une ligne | `Ctrl+Shift+K` | `Cmd+Shift+K` |
| Commenter/Décommenter | `Ctrl+/` | `Cmd+/` |
| Trouver dans le fichier | `Ctrl+F` | `Cmd+F` |
| Remplacer dans le fichier | `Ctrl+H` | `Cmd+H` |
| Sauvegarder | `Ctrl+S` | `Cmd+S` |
| Multi-curseurs | `Ctrl+Alt+↓` | `Cmd+Option+↓` |

### Configuration recommandée pour JavaScript

Créez un fichier `.vscode/settings.json` dans votre projet :

```json
{
    "editor.fontSize": 14,
    "editor.tabSize": 2,
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.wordWrap": "on",
    "editor.minimap.enabled": true,
    "files.autoSave": "afterDelay",
    "files.autoSaveDelay": 1000,
    "emmet.includeLanguages": {
        "javascript": "javascriptreact"
    },
    "javascript.updateImportsOnFileMove.enabled": "always",
    "editor.suggestSelection": "first"
}
```

### Configuration Prettier

Créez un fichier `.prettierrc` à la racine de votre projet :

```json
{
    "semi": true,
    "singleQuote": true,
    "tabWidth": 2,
    "trailingComma": "es5",
    "printWidth": 80,
    "bracketSpacing": true,
    "arrowParens": "avoid"
}
```

---

## 4. Node.js — JavaScript hors du navigateur

### Qu'est-ce que Node.js ?

**Node.js** est un **environnement d'exécution JavaScript** qui permet d'exécuter du JavaScript en dehors du navigateur, directement sur votre ordinateur ou un serveur.

Il est basé sur le moteur **V8** de Chrome, mais sans le navigateur.

**Télécharger Node.js :** [nodejs.org](https://nodejs.org/)

> 💡 Choisissez la version **LTS** (Long Term Support) — elle est plus stable pour la production.

### Vérifier l'installation

Ouvrez un terminal et tapez :

```bash
# Vérifier la version de Node.js
node --version
# Résultat attendu : v18.x.x ou v20.x.x (ou plus récent)

# Vérifier la version de npm (Node Package Manager)
npm --version
# Résultat attendu : 9.x.x ou 10.x.x

# Lancer une console Node.js interactive (REPL)
node
# Vous pouvez maintenant taper du JavaScript !
# > 2 + 2
# 4
# > console.log("Bonjour depuis Node.js !")
# Bonjour depuis Node.js !
# Tapez Ctrl+C deux fois pour quitter
```

### Exécuter un fichier JavaScript avec Node.js

```bash
# Créer un fichier test
echo 'console.log("Bonjour depuis Node.js !");' > mon-script.js

# Exécuter le fichier
node mon-script.js
# Résultat : Bonjour depuis Node.js !
```

### Exemple pratique avec Node.js

Créez un fichier `calcul.js` :

```javascript
// calcul.js — Exemple de script Node.js

// Node.js dispose d'un module 'readline' pour lire les entrées utilisateur
const readline = require('readline');

// Créer une interface de lecture
const rl = readline.createInterface({
  input: process.stdin,   // Lire depuis le terminal
  output: process.stdout  // Écrire vers le terminal
});

// Poser une question à l'utilisateur
rl.question('Entrez le premier nombre : ', (nombre1) => {
  rl.question('Entrez le deuxième nombre : ', (nombre2) => {
    
    // Convertir les chaînes en nombres
    const n1 = parseFloat(nombre1);
    const n2 = parseFloat(nombre2);
    
    // Effectuer les calculs
    console.log('\n=== Résultats ===');
    console.log(`Addition      : ${n1} + ${n2} = ${n1 + n2}`);
    console.log(`Soustraction  : ${n1} - ${n2} = ${n1 - n2}`);
    console.log(`Multiplication : ${n1} × ${n2} = ${n1 * n2}`);
    console.log(`Division      : ${n1} ÷ ${n2} = ${(n1 / n2).toFixed(4)}`);
    
    // Fermer l'interface
    rl.close();
  });
});
```

Exécutez-le :
```bash
node calcul.js
```

### npm — Le gestionnaire de packages

**npm** (Node Package Manager) est installé automatiquement avec Node.js. Il permet d'installer des milliers de bibliothèques créées par la communauté.

```bash
# Initialiser un nouveau projet Node.js
mkdir mon-projet
cd mon-projet
npm init -y
# Crée un fichier package.json qui décrit votre projet

# Installer une bibliothèque (exemple : lodash, une utilitaire JS)
npm install lodash

# Voir les packages installés
npm list

# Désinstaller une bibliothèque
npm uninstall lodash

# Installer une bibliothèque uniquement pour le développement
npm install --save-dev eslint

# Mettre à jour tous les packages
npm update
```

**Structure d'un fichier `package.json` :**

```json
{
  "name": "mon-projet",
  "version": "1.0.0",
  "description": "Mon premier projet JavaScript",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js",
    "test": "echo \"Aucun test configuré\""
  },
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "eslint": "^8.50.0"
  },
  "author": "Votre Nom",
  "license": "MIT"
}
```

---

## 5. Votre premier projet structuré

### Structure de projet recommandée

```
mon-projet/
├── index.html          # Page HTML principale
├── css/
│   └── style.css       # Styles CSS
├── js/
│   ├── main.js         # Point d'entrée JavaScript principal
│   ├── utils.js        # Fonctions utilitaires
│   └── data.js         # Données et configuration
├── images/             # Images du projet
├── .vscode/
│   └── settings.json   # Configuration VS Code
├── .prettierrc         # Configuration Prettier
└── README.md           # Documentation du projet
```

### Exemple de projet minimal fonctionnel

**`index.html`**
```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mon Projet JavaScript</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <div class="container">
        <h1 id="titre">Mon Application JavaScript</h1>
        <p id="description">Chargement...</p>
        <button id="btnAction">Cliquer ici</button>
        <div id="resultat"></div>
    </div>

    <!-- Les scripts se placent avant la fermeture de </body> -->
    <script src="js/utils.js"></script>
    <script src="js/main.js"></script>
</body>
</html>
```

**`css/style.css`**
```css
/* Style de base pour notre projet */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Arial, sans-serif;
    background-color: #f0f2f5;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}

.container {
    background: white;
    padding: 2rem;
    border-radius: 10px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    text-align: center;
    max-width: 500px;
    width: 90%;
}

h1 {
    color: #2c3e50;
    margin-bottom: 1rem;
}

button {
    background: #3498db;
    color: white;
    border: none;
    padding: 10px 25px;
    border-radius: 5px;
    font-size: 16px;
    cursor: pointer;
    margin-top: 1rem;
    transition: background 0.3s;
}

button:hover {
    background: #2980b9;
}

#resultat {
    margin-top: 1rem;
    padding: 1rem;
    border-radius: 5px;
    min-height: 50px;
}
```

**`js/utils.js`**
```javascript
// utils.js — Fonctions utilitaires réutilisables

/**
 * Formate une date en français
 * @param {Date} date - L'objet Date à formater
 * @returns {string} - La date formatée en français
 */
function formaterDate(date) {
    return date.toLocaleDateString('fr-FR', {
        weekday: 'long',
        year: 'numeric',
        month: 'long',
        day: 'numeric'
    });
}

/**
 * Formate un nombre en euros
 * @param {number} montant - Le montant à formater
 * @returns {string} - Le montant formaté en euros
 */
function formaterEuros(montant) {
    return new Intl.NumberFormat('fr-FR', {
        style: 'currency',
        currency: 'EUR'
    }).format(montant);
}

/**
 * Génère un nombre aléatoire entre min et max (inclus)
 * @param {number} min - Valeur minimale
 * @param {number} max - Valeur maximale
 * @returns {number} - Un nombre aléatoire
 */
function nombreAleatoire(min, max) {
    return Math.floor(Math.random() * (max - min + 1)) + min;
}
```

**`js/main.js`**
```javascript
// main.js — Code principal de l'application

// Attendre que la page soit complètement chargée
document.addEventListener('DOMContentLoaded', function() {
    console.log('Application démarrée !');
    
    // Récupérer les éléments HTML
    const titre = document.getElementById('titre');
    const description = document.getElementById('description');
    const btnAction = document.getElementById('btnAction');
    const resultat = document.getElementById('resultat');
    
    // Mettre à jour la description avec la date actuelle
    const maintenant = new Date();
    description.textContent = `Nous sommes le ${formaterDate(maintenant)}`;
    
    // Compter les clics
    let nombreClics = 0;
    
    // Gérer le clic sur le bouton
    btnAction.addEventListener('click', function() {
        nombreClics++;
        
        // Générer un nombre aléatoire
        const nombre = nombreAleatoire(1, 100);
        
        // Afficher le résultat
        resultat.style.backgroundColor = '#e8f5e9';
        resultat.innerHTML = `
            <p>Vous avez cliqué <strong>${nombreClics}</strong> fois.</p>
            <p>Nombre aléatoire : <strong>${nombre}</strong></p>
            <p>Valeur fictive : <strong>${formaterEuros(nombre * 9.99)}</strong></p>
        `;
    });
    
    // Changer le titre au survol
    titre.addEventListener('mouseenter', function() {
        this.style.color = '#3498db';
    });
    
    titre.addEventListener('mouseleave', function() {
        this.style.color = '#2c3e50';
    });
});
```

---

## 6. Exercices

### Exercice 1 — Configuration de l'environnement

**Objectif :** Installer et configurer votre environnement de développement.

**Étapes :**
1. Installer VS Code depuis [code.visualstudio.com](https://code.visualstudio.com/)
2. Installer les extensions : Live Server, ESLint, Prettier
3. Installer Node.js depuis [nodejs.org](https://nodejs.org/)
4. Vérifier l'installation avec `node --version` et `npm --version`

**Validation :**
```bash
# Ces commandes doivent fonctionner sans erreur :
node --version  # Ex: v20.10.0
npm --version   # Ex: 10.2.3
```

### Exercice 2 — Premier projet

**Objectif :** Créer votre premier projet avec la structure recommandée.

**Corrigé :** Voir la structure de projet ci-dessus. Copiez les fichiers et ouvrez `index.html` avec Live Server (clic droit → "Open with Live Server").

### Exercice 3 — Console du navigateur

**Objectif :** Explorer les outils développeur.

**Consigne :** Ouvrez la console de Chrome et exécutez :

```javascript
// 1. Afficher toutes les méthodes de l'objet Math
console.log(Object.getOwnPropertyNames(Math));

// 2. Calculer quelques valeurs mathématiques
console.log("PI =", Math.PI);
console.log("racine de 144 =", Math.sqrt(144));
console.log("2 puissance 10 =", Math.pow(2, 10));

// 3. Modifier la page en cours
document.body.style.fontFamily = "Georgia, serif";
document.title = "Je modifie le titre !";

// 4. Afficher des informations sur le navigateur
console.log("Navigateur :", navigator.userAgent);
console.log("Langue :", navigator.language);
console.log("Largeur écran :", screen.width, "px");
console.log("Hauteur écran :", screen.height, "px");
```

---

## 📚 Ressources officielles

- [VS Code — Site officiel](https://code.visualstudio.com/)
- [VS Code — Documentation officielle](https://code.visualstudio.com/docs)
- [Node.js — Site officiel](https://nodejs.org/)
- [npm — Documentation](https://docs.npmjs.com/)
- [Chrome DevTools — Documentation](https://developer.chrome.com/docs/devtools/)
- [Prettier — Documentation](https://prettier.io/docs/en/index.html)

---

## 🔑 Points clés à retenir

| Outil | Rôle | Utilisation |
|-------|------|-------------|
| Chrome DevTools | Debugger, tester | `F12` dans Chrome |
| VS Code | Écrire le code | Gratuit, très puissant |
| Live Server | Voir les modifications en temps réel | Extension VS Code |
| Node.js | JavaScript hors navigateur | Installer depuis nodejs.org |
| npm | Gestionnaire de packages | Inclus avec Node.js |

---

**Suite du cours :** [03 — Bases de JavaScript →](../03-basics/README.md)
