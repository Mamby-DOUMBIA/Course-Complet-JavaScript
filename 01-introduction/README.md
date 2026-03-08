# 01 — Introduction à JavaScript

> **Niveau :** Débutant  
> **Durée estimée :** 2 heures  
> **Prérequis :** Aucun

---

## Table des matières

1. [Qu'est-ce que JavaScript ?](#1-quest-ce-que-javascript-)
2. [Histoire du langage](#2-histoire-du-langage)
3. [Rôle de JavaScript dans le Web](#3-rôle-de-javascript-dans-le-web)
4. [JavaScript côté client vs côté serveur](#4-javascript-côté-client-vs-côté-serveur)
5. [ECMAScript et évolution du langage](#5-ecmascript-et-évolution-du-langage)
6. [Votre premier programme JavaScript](#6-votre-premier-programme-javascript)
7. [Exercices](#7-exercices)

---

## 1. Qu'est-ce que JavaScript ?

### Explication simple et pédagogique

Imaginez une page web comme une maison :

- **HTML** est la **structure** de la maison : les murs, les fenêtres, les portes.
- **CSS** est la **décoration** : les couleurs, les rideaux, les meubles.
- **JavaScript** est **l'électricité et la mécanique** : les lumières qui s'allument quand on clique sur un interrupteur, la porte qui s'ouvre automatiquement, la sonnette qui fait du bruit.

Sans JavaScript, une page web est **statique** — elle ne réagit pas aux actions de l'utilisateur. Avec JavaScript, elle devient **interactive** et **dynamique**.

### Définition technique

JavaScript est un **langage de programmation de haut niveau**, **interprété**, **orienté objet** et **fonctionnel**, initialement conçu pour rendre les pages web interactives dans un navigateur.

Ses caractéristiques principales :

| Caractéristique | Description |
|-----------------|-------------|
| **Interprété** | Le code est exécuté directement, sans compilation préalable |
| **Dynamiquement typé** | Les variables n'ont pas de type fixe |
| **Multi-paradigme** | Supporte la POO, la programmation fonctionnelle, et impérative |
| **Événementiel** | Réagit aux actions de l'utilisateur (clics, frappes clavier…) |
| **Single-threaded** | Exécute une seule instruction à la fois |
| **Langage à prototype** | L'héritage se fait via des prototypes, pas des classes classiques |

---

## 2. Histoire du langage

### La naissance de JavaScript (1995)

En **1995**, **Brendan Eich**, ingénieur chez Netscape Communications, crée un nouveau langage de programmation en seulement **10 jours**. Ce langage s'appelle d'abord **Mocha**, puis **LiveScript**, et enfin **JavaScript**.

> ⚠️ **Attention :** JavaScript n'a **aucun lien** avec Java ! Le nom "JavaScript" a été choisi pour des raisons marketing, car Java était très populaire à l'époque. Les deux langages sont très différents.

### Chronologie des événements majeurs

```
1995 ─── Brendan Eich crée JavaScript chez Netscape en 10 jours
         Nom initial : Mocha → LiveScript → JavaScript

1996 ─── Microsoft crée JScript (leur propre version de JavaScript)
         Les deux langages créent des incompatibilités entre navigateurs

1997 ─── Première standardisation : ECMAScript 1 (ES1)
         L'organisme ECMA International standardise le langage

1999 ─── ECMAScript 3 (ES3) : expressions régulières, try/catch

2009 ─── ECMAScript 5 (ES5) : mode strict, JSON, méthodes Array
         Node.js est créé par Ryan Dahl : JavaScript côté serveur !

2015 ─── ECMAScript 6 / ES2015 : révolution majeure
         let, const, classes, arrow functions, Promises, modules…

2016 ─── ES2016 : Array.includes(), opérateur **
2017 ─── ES2017 : async/await, Object.values(), Object.entries()
2018 ─── ES2018 : rest/spread pour objets, Promise.finally()
2019 ─── ES2019 : Array.flat(), Object.fromEntries()
2020 ─── ES2020 : Optional chaining (?.), Nullish coalescing (??)
2021 ─── ES2021 : String.replaceAll(), Promise.any()
2022 ─── ES2022 : await au niveau du module, Array.at()
2023 ─── ES2023 : Array.findLast(), Array.toSorted()
2024 ─── ES2024 : Object.groupBy(), Promise.withResolvers()
```

### L'importance de la standardisation

Avant la standardisation, chaque navigateur avait sa propre version de JavaScript, ce qui rendait le développement web cauchemardesque. Les développeurs devaient écrire du code différent pour Internet Explorer, Netscape Navigator, etc.

La standardisation par **ECMA International** a permis à tous les navigateurs d'implémenter le même langage.

**Référence officielle :** [ECMAScript Specification — tc39.es](https://tc39.es/ecma262/)

---

## 3. Rôle de JavaScript dans le Web

### La trinité du web front-end

```
┌──────────────────────────────────────────────┐
│                  PAGE WEB                    │
│                                              │
│  ┌─────────┐  ┌─────────┐  ┌─────────────┐  │
│  │  HTML   │  │   CSS   │  │ JavaScript  │  │
│  │         │  │         │  │             │  │
│  │Structure│  │ Apparence│  │  Comportement│  │
│  │Contenu  │  │ Couleurs │  │  Interaction│  │
│  │Balises  │  │ Mise en  │  │  Logique    │  │
│  │         │  │ page     │  │  Dynamisme  │  │
│  └─────────┘  └─────────┘  └─────────────┘  │
└──────────────────────────────────────────────┘
```

### Ce que JavaScript permet de faire

**Dans le navigateur (front-end) :**

- 🖱️ Réagir aux clics, survols, frappes clavier
- 🎨 Modifier dynamiquement le contenu HTML et le style CSS
- ✅ Valider les formulaires avant envoi au serveur
- 🌐 Envoyer et recevoir des données sans recharger la page (AJAX / Fetch)
- 🎭 Créer des animations et des transitions
- 📊 Afficher des graphiques et visualisations de données
- 🎮 Créer des jeux dans le navigateur
- 📱 Créer des applications web progressives (PWA)

**Côté serveur (back-end avec Node.js) :**

- 🖥️ Créer des serveurs web et des API REST
- 🗄️ Interagir avec des bases de données
- 📁 Lire et écrire des fichiers
- 🔐 Gérer l'authentification et les sessions
- 📧 Envoyer des emails
- ⚙️ Automatiser des tâches

**Applications de bureau et mobiles :**

- 🖥️ Applications de bureau avec [Electron](https://www.electronjs.org/) (VS Code lui-même est en Electron !)
- 📱 Applications mobiles avec [React Native](https://reactnative.dev/)

---

## 4. JavaScript côté client vs côté serveur

### JavaScript côté client (dans le navigateur)

Le code JavaScript s'exécute **dans le navigateur de l'utilisateur**. C'est l'usage original et le plus courant.

```
┌─────────────────────────────────────────────────┐
│              NAVIGATEUR WEB                      │
│                                                  │
│  ┌─────────────────────────────────────────┐    │
│  │           Moteur JavaScript              │    │
│  │                                          │    │
│  │   Chrome → V8                           │    │
│  │   Firefox → SpiderMonkey                │    │
│  │   Safari → JavaScriptCore               │    │
│  │   Edge → V8                             │    │
│  │                                          │    │
│  │  Votre code JavaScript s'exécute ici    │    │
│  └─────────────────────────────────────────┘    │
│                                                  │
│  Accès à : DOM, window, document, localStorage  │
└─────────────────────────────────────────────────┘
```

**Avantages :**
- Réactivité immédiate (pas besoin de contacter le serveur)
- Allège la charge du serveur
- Expérience utilisateur fluide

**Inconvénients :**
- Le code est visible par l'utilisateur (à ne pas y mettre de secrets !)
- Dépend du navigateur et de ses capacités
- Peut être désactivé par l'utilisateur

### JavaScript côté serveur (Node.js)

Depuis **2009**, grâce à **Node.js**, JavaScript peut aussi s'exécuter **en dehors du navigateur**, directement sur un serveur.

```
┌──────────────────────────────────────────────────────┐
│                     SERVEUR                           │
│                                                       │
│  ┌──────────────────────────────────────────────┐    │
│  │                  Node.js                      │    │
│  │                                               │    │
│  │  Moteur V8 de Chrome + APIs système           │    │
│  │                                               │    │
│  │  Votre code JavaScript s'exécute ici          │    │
│  └──────────────────────────────────────────────┘    │
│                                                       │
│  Accès à : système de fichiers, réseau, bases de     │
│  données, variables d'environnement...               │
└──────────────────────────────────────────────────────┘
```

**Avantages :**
- Un seul langage pour le front-end ET le back-end
- Grande communauté et écosystème npm
- Très performant pour les applications I/O intensives

**Référence :** [Node.js Documentation officielle](https://nodejs.org/en/docs)

---

## 5. ECMAScript et évolution du langage

### Qu'est-ce qu'ECMAScript ?

**ECMAScript** est la **spécification officielle** du langage JavaScript. C'est un document technique qui définit exactement comment JavaScript doit fonctionner.

- **ECMA International** est l'organisme de standardisation
- **TC39** est le comité technique qui fait évoluer la spécification
- Chaque navigateur implémente cette spécification dans son moteur JavaScript

En pratique : JavaScript = langage que vous écrivez / ECMAScript = spécification officielle

### Versions majeures et leurs apports

#### ES5 (2009) — La modernisation

```javascript
// ES5 a introduit :

// 1. Le mode strict — rend JavaScript plus sécurisé
'use strict';

// 2. Les méthodes Array
var nombres = [1, 2, 3, 4, 5];
var doubles = nombres.map(function(n) { return n * 2; });
console.log(doubles); // [2, 4, 6, 8, 10]

// 3. JSON natif
var json = JSON.stringify({ nom: 'Alice', age: 30 });
console.log(json); // '{"nom":"Alice","age":30}'
var objet = JSON.parse(json);
console.log(objet.nom); // 'Alice'

// 4. Object.keys()
var personne = { nom: 'Bob', age: 25, ville: 'Paris' };
var cles = Object.keys(personne);
console.log(cles); // ['nom', 'age', 'ville']
```

#### ES6 / ES2015 — La révolution

ES6 est la version la plus importante de l'histoire de JavaScript. Elle a profondément modernisé le langage.

```javascript
// ES6 a introduit :

// 1. let et const (nouvelles façons de déclarer des variables)
let age = 25;        // variable modifiable
const PI = 3.14159;  // constante non modifiable

// 2. Arrow functions (fonctions fléchées)
const doubler = (n) => n * 2;
console.log(doubler(5)); // 10

// 3. Template literals (chaînes de caractères améliorées)
const prenom = 'Alice';
const message = `Bonjour ${prenom} ! Tu as ${age} ans.`;
console.log(message); // Bonjour Alice ! Tu as 25 ans.

// 4. Destructuring (décomposition)
const [premier, deuxieme] = [10, 20, 30];
console.log(premier);  // 10
console.log(deuxieme); // 20

const { nom, ville } = { nom: 'Bob', age: 30, ville: 'Lyon' };
console.log(nom);  // Bob
console.log(ville); // Lyon

// 5. Classes
class Animal {
  constructor(nom) {
    this.nom = nom;
  }
  parler() {
    console.log(`${this.nom} fait un bruit.`);
  }
}

const chien = new Animal('Rex');
chien.parler(); // Rex fait un bruit.

// 6. Modules (import/export)
// export default function saluer() { ... }
// import saluer from './saluer.js';

// 7. Promises (pour le code asynchrone)
const promesse = new Promise((resolve, reject) => {
  setTimeout(() => resolve('Données reçues !'), 1000);
});
promesse.then(data => console.log(data)); // Données reçues ! (après 1 seconde)

// 8. Spread operator
const tableau1 = [1, 2, 3];
const tableau2 = [4, 5, 6];
const fusion = [...tableau1, ...tableau2];
console.log(fusion); // [1, 2, 3, 4, 5, 6]
```

#### ES2017 — async/await

```javascript
// async/await : la façon moderne de gérer le code asynchrone

async function recupererDonnees() {
  try {
    const reponse = await fetch('https://api.example.com/data');
    const donnees = await reponse.json();
    console.log(donnees);
  } catch (erreur) {
    console.error('Erreur :', erreur);
  }
}

recupererDonnees();
```

#### ES2020 — Optional Chaining et Nullish Coalescing

```javascript
// Optional chaining : accéder à une propriété sans erreur si l'objet est null
const utilisateur = null;
const nom = utilisateur?.profil?.nom; // undefined (pas d'erreur !)
console.log(nom); // undefined

// Sans optional chaining, ceci provoquerait une erreur :
// const nom = utilisateur.profil.nom; // TypeError: Cannot read properties of null

// Nullish coalescing : valeur par défaut si null ou undefined
const prenom = null ?? 'Inconnu';
console.log(prenom); // 'Inconnu'

const ville = 'Paris' ?? 'Ville inconnue';
console.log(ville); // 'Paris'
```

---

## 6. Votre premier programme JavaScript

### Méthode 1 : Directement dans le navigateur

Ouvrez votre navigateur (Chrome recommandé) et appuyez sur **F12** pour ouvrir les **outils développeur**. Cliquez sur l'onglet **Console**.

Tapez ceci et appuyez sur Entrée :

```javascript
console.log("Bonjour, monde !");
```

Vous verrez s'afficher : `Bonjour, monde !`

> 💡 `console.log()` est la fonction de base pour afficher des informations dans la console. Vous l'utiliserez constamment pour déboguer votre code.

### Méthode 2 : Dans un fichier HTML

Créez un fichier `index.html` :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mon premier JavaScript</title>
</head>
<body>
    <h1>Ma première page JavaScript</h1>
    <p id="message">Ce texte va changer...</p>
    <button id="monBouton">Cliquez ici !</button>

    <!-- Le JavaScript se place avant la fermeture de </body> -->
    <script>
        // Ceci est un commentaire — JavaScript l'ignore
        
        // Afficher un message dans la console
        console.log("La page est chargée !");
        
        // Afficher une boîte de dialogue
        // alert("Bonjour depuis JavaScript !");
        
        // Modifier le contenu d'un élément HTML
        const paragraphe = document.getElementById("message");
        paragraphe.textContent = "JavaScript a modifié ce texte !";
        
        // Réagir à un clic sur un bouton
        const bouton = document.getElementById("monBouton");
        bouton.addEventListener("click", function() {
            alert("Vous avez cliqué sur le bouton !");
        });
    </script>
</body>
</html>
```

### Méthode 3 : Fichier JavaScript externe (recommandé)

Dans les vrais projets, on sépare le JavaScript dans un fichier `.js` :

**Fichier : `index.html`**
```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Mon projet JS</title>
</head>
<body>
    <h1>Mon application</h1>
    
    <!-- Lier le fichier JavaScript externe -->
    <script src="script.js"></script>
</body>
</html>
```

**Fichier : `script.js`**
```javascript
// Tout le JavaScript est dans ce fichier séparé
console.log("Fichier JavaScript chargé !");

// Afficher la date et l'heure actuelles
const maintenant = new Date();
console.log("Nous sommes le : " + maintenant.toLocaleDateString('fr-FR'));
console.log("Il est : " + maintenant.toLocaleTimeString('fr-FR'));

// Un calcul simple
const prix = 49.99;
const tva = 0.20; // 20%
const prixTTC = prix * (1 + tva);
console.log(`Prix HT : ${prix}€`);
console.log(`TVA (20%) : ${(prix * tva).toFixed(2)}€`);
console.log(`Prix TTC : ${prixTTC.toFixed(2)}€`);
```

### Analyse ligne par ligne

```javascript
// Ligne 1 : commentaire monoligne — ignoré par JavaScript
console.log("Fichier JavaScript chargé !");
//  ^         ^
//  |         |
//  |         "Fichier JavaScript chargé !" est une chaîne de caractères
//  |         (du texte entre guillemets)
//  |
//  console est un objet global fourni par le navigateur
//  .log() est une méthode de cet objet qui affiche dans la console

const maintenant = new Date();
// const : déclare une constante (valeur non modifiable)
// maintenant : nom de la variable (nous choisissons ce nom)
// = : opérateur d'affectation
// new Date() : crée un objet représentant la date et l'heure actuelles

console.log("Nous sommes le : " + maintenant.toLocaleDateString('fr-FR'));
// "Nous sommes le : " : texte fixe
// + : opérateur de concaténation (colle deux textes ensemble)
// maintenant.toLocaleDateString('fr-FR') : formate la date en français
```

---

## 7. Exercices

### Exercice 1 — Hello World personnalisé

**Objectif :** Afficher un message de bienvenue personnalisé dans la console.

**Consigne :** Créez un fichier `exercice1.js` qui :
1. Stocke votre prénom dans une variable
2. Stocke votre âge dans une variable
3. Affiche : "Bonjour, je m'appelle [prénom] et j'ai [âge] ans."

**Corrigé :**

```javascript
// exercice1.js — Corrigé

// Étape 1 : Stocker les informations dans des variables
const prenom = "Marie";  // Remplacez par votre prénom
const age = 28;          // Remplacez par votre âge

// Étape 2 : Afficher le message dans la console
console.log("Bonjour, je m'appelle " + prenom + " et j'ai " + age + " ans.");

// Version améliorée avec les template literals (ES6)
console.log(`Bonjour, je m'appelle ${prenom} et j'ai ${age} ans.`);
```

### Exercice 2 — Calcul simple

**Objectif :** Faire des calculs mathématiques et afficher les résultats.

**Consigne :** Créez un programme qui calcule l'aire et le périmètre d'un rectangle.

**Corrigé :**

```javascript
// exercice2.js — Corrigé

// Dimensions du rectangle
const longueur = 8;  // en mètres
const largeur = 5;   // en mètres

// Calculs
const aire = longueur * largeur;
const perimetre = 2 * (longueur + largeur);

// Affichage des résultats
console.log("=== Calcul du rectangle ===");
console.log(`Longueur : ${longueur} m`);
console.log(`Largeur  : ${largeur} m`);
console.log(`Aire     : ${aire} m²`);
console.log(`Périmètre: ${perimetre} m`);
```

### Exercice 3 — Page HTML interactive

**Objectif :** Créer une page HTML qui affiche un message quand on clique sur un bouton.

**Corrigé :**

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Exercice 3</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 20px; }
        button { padding: 10px 20px; font-size: 16px; cursor: pointer; }
        #resultat { margin-top: 20px; color: green; font-size: 18px; }
    </style>
</head>
<body>
    <h1>Mon premier bouton JavaScript</h1>
    <button id="btn">Cliquez ici !</button>
    <div id="resultat"></div>

    <script>
        // Récupérer les éléments HTML
        const bouton = document.getElementById('btn');
        const resultat = document.getElementById('resultat');
        
        // Compter les clics
        let compteur = 0;
        
        // Quand on clique sur le bouton
        bouton.addEventListener('click', function() {
            compteur = compteur + 1;
            resultat.textContent = `Vous avez cliqué ${compteur} fois !`;
        });
    </script>
</body>
</html>
```

---

## 📚 Ressources pour aller plus loin

- [MDN — Introduction à JavaScript (FR)](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Introduction)
- [JavaScript.info — Introduction](https://javascript.info/intro)
- [Histoire de JavaScript — Brendan Eich](https://brendaneich.com/)
- [TC39 — Comité ECMAScript](https://tc39.es/)
- [ECMAScript 2024 — Spécification officielle](https://tc39.es/ecma262/)

---

## 🔑 Points clés à retenir

| Concept | À retenir |
|---------|-----------|
| JavaScript | Langage de programmation pour le Web |
| Créé en | 1995 par Brendan Eich chez Netscape |
| ECMAScript | Spécification officielle du langage |
| Versions | ES5 (2009), ES6 (2015) sont les plus importantes |
| Utilisation | Front-end (navigateur) et back-end (Node.js) |
| `console.log()` | Afficher des informations pour déboguer |

---

**Suite du cours :** [02 — Environnement de développement →](../02-environment/README.md)
