# 05 — Fonctions

> **Niveau :** Débutant → Intermédiaire  
> **Durée estimée :** 4 heures  
> **Prérequis :** Sections 03 et 04

---

## Table des matières

1. [Qu'est-ce qu'une fonction ?](#1-quest-ce-quune-fonction-)
2. [Déclaration de fonctions](#2-déclaration-de-fonctions)
3. [Expressions de fonctions](#3-expressions-de-fonctions)
4. [Fonctions fléchées (Arrow Functions)](#4-fonctions-fléchées-arrow-functions)
5. [Paramètres et arguments](#5-paramètres-et-arguments)
6. [Valeurs de retour](#6-valeurs-de-retour)
7. [Paramètres par défaut](#7-paramètres-par-défaut)
8. [Fonctions récursives](#8-fonctions-récursives)
9. [Portée des variables (Scope)](#9-portée-des-variables-scope)
10. [Exercices pratiques](#10-exercices-pratiques)

---

## 1. Qu'est-ce qu'une fonction ?

### Explication simple

Une **fonction** est un **bloc de code réutilisable** qui effectue une tâche spécifique. Imaginez une machine à café :

```
┌──────────────────────────────────────────────────┐
│              MACHINE À CAFÉ                       │
│                                                   │
│  ENTRÉES (paramètres)    SORTIE (valeur retour)   │
│  ──────────────────→     ──────────────────→      │
│                                                   │
│  eau + café + quantité   → tasse de café chaud    │
│                                                   │
│  Vous n'avez pas besoin de savoir comment elle    │
│  fonctionne à l'intérieur — vous l'utilisez !     │
└──────────────────────────────────────────────────┘
```

Une fonction :
- **Reçoit** des données (paramètres/arguments)
- **Traite** ces données
- **Retourne** un résultat

### Pourquoi utiliser des fonctions ?

```javascript
// ❌ SANS fonctions : code répétitif et difficile à maintenir
const prixPomme = 1.50;
const prixBanane = 0.80;
const prixOrange = 2.20;

const ttcPomme = prixPomme * 1.055;
const ttcBanane = prixBanane * 1.055;
const ttcOrange = prixOrange * 1.055;
// Et si le taux de TVA change ? Il faut modifier partout...

// ✅ AVEC fonctions : code réutilisable, lisible, maintenable
function calculerTTC(prixHT) {
    const TVA = 0.055; // Modification en UN SEUL endroit
    return prixHT * (1 + TVA);
}

const ttcPomme2 = calculerTTC(1.50);
const ttcBanane2 = calculerTTC(0.80);
const ttcOrange2 = calculerTTC(2.20);
```

---

## 2. Déclaration de fonctions

### Syntaxe complète

```javascript
function nomDeLaFonction(parametre1, parametre2) {
    // Corps de la fonction
    // Code à exécuter
    return valeurDeRetour; // Optionnel
}
```

### Exemples progressifs

```javascript
// Exemple 1 : Fonction sans paramètre et sans retour
function direBonjour() {
    console.log("Bonjour tout le monde !");
}

direBonjour(); // Appel de la fonction → affiche "Bonjour tout le monde !"
direBonjour(); // Peut être appelée plusieurs fois
direBonjour(); // Chaque appel exécute le code

// Exemple 2 : Fonction avec un paramètre
function saluer(prenom) {
    console.log(`Bonjour, ${prenom} !`);
}

saluer("Alice");  // Bonjour, Alice !
saluer("Bob");    // Bonjour, Bob !
saluer("Charlie"); // Bonjour, Charlie !

// Exemple 3 : Fonction avec plusieurs paramètres
function calculerAire(longueur, largeur) {
    const aire = longueur * largeur;
    return aire;
}

const aireRectangle = calculerAire(10, 5);
console.log(`Aire : ${aireRectangle} m²`); // Aire : 50 m²

const aireAutre = calculerAire(7, 3);
console.log(`Aire : ${aireAutre} m²`); // Aire : 21 m²

// Exemple 4 : Fonction avec logique complexe
function evaluerNote(note) {
    if (note < 0 || note > 20) {
        return "Note invalide (doit être entre 0 et 20)";
    }
    
    if (note >= 16) return "Très bien";
    if (note >= 14) return "Bien";
    if (note >= 12) return "Assez bien";
    if (note >= 10) return "Passable";
    return "Insuffisant";
}

console.log(evaluerNote(17)); // "Très bien"
console.log(evaluerNote(11)); // "Passable"
console.log(evaluerNote(5));  // "Insuffisant"
console.log(evaluerNote(25)); // "Note invalide"

// Exemple 5 : Fonction qui retourne un objet
function creerPersonne(prenom, nom, age, ville) {
    return {
        prenom: prenom,
        nom: nom,
        age: age,
        ville: ville,
        presentation: function() {
            return `Je m'appelle ${prenom} ${nom}, j'ai ${age} ans et j'habite à ${ville}.`;
        }
    };
}

const alice = creerPersonne("Alice", "Dupont", 28, "Paris");
console.log(alice.prenom);         // Alice
console.log(alice.presentation()); // Je m'appelle Alice Dupont...
```

### Le hoisting des déclarations de fonctions

```javascript
// Les déclarations de fonctions sont "hissées" (hoisted)
// Vous pouvez appeler la fonction AVANT de la déclarer !

console.log(additionner(3, 5)); // 8 — Fonctionne ! Même déclaré plus bas

function additionner(a, b) {
    return a + b;
}

// Ceci est unique aux déclarations de fonctions (pas aux expressions)
```

---

## 3. Expressions de fonctions

### Définition

Une **expression de fonction** est une fonction assignée à une variable. Contrairement aux déclarations, elle n'est PAS hoistée.

```javascript
// Syntaxe : assigner une fonction à une variable
const maFonction = function(parametre) {
    return parametre * 2;
};

// Appel
console.log(maFonction(5)); // 10

// Expressions de fonctions nommées
const calculer = function calculerSomme(a, b) {
    return a + b;
};
console.log(calculer(3, 4)); // 7

// Différence avec la déclaration : pas de hoisting
// additionner2(3, 4); // ❌ ReferenceError — pas encore définie

const additionner2 = function(a, b) {
    return a + b;
};

additionner2(3, 4); // ✅ Fonctionne maintenant

// Utilisation comme argument (callback)
const nombres = [3, 1, 4, 1, 5, 9, 2, 6];

const tries = nombres.sort(function(a, b) {
    return a - b; // Tri croissant
});
console.log(tries); // [1, 1, 2, 3, 4, 5, 6, 9]

// Fonctions anonymes passées directement
setTimeout(function() {
    console.log("Affiché après 2 secondes !");
}, 2000);
```

---

## 4. Fonctions fléchées (Arrow Functions)

### Explication simple

Les fonctions fléchées (arrow functions) sont une syntaxe plus courte et moderne (ES6) pour écrire des fonctions.

### Syntaxe progressive

```javascript
// Déclaration classique
function doubler(n) {
    return n * 2;
}

// Étape 1 : Expression de fonction
const doubler2 = function(n) {
    return n * 2;
};

// Étape 2 : Arrow function (avec corps et return explicite)
const doubler3 = (n) => {
    return n * 2;
};

// Étape 3 : Si un seul paramètre, parenthèses optionnelles
const doubler4 = n => {
    return n * 2;
};

// Étape 4 : Si le corps est une seule expression, return implicite
const doubler5 = n => n * 2;

// Toutes ces fonctions font la même chose !
console.log(doubler(5));  // 10
console.log(doubler2(5)); // 10
console.log(doubler3(5)); // 10
console.log(doubler4(5)); // 10
console.log(doubler5(5)); // 10
```

### Exemples détaillés

```javascript
// Zéro paramètre : parenthèses obligatoires
const direBonjour = () => "Bonjour !";
console.log(direBonjour()); // "Bonjour !"

// Un paramètre : parenthèses optionnelles
const carre = x => x * x;
console.log(carre(4)); // 16

// Plusieurs paramètres : parenthèses obligatoires
const additionner = (a, b) => a + b;
console.log(additionner(3, 4)); // 7

// Corps complexe (plusieurs lignes) : accolades + return
const evaluerNote = note => {
    if (note >= 16) return "Très bien";
    if (note >= 14) return "Bien";
    if (note >= 10) return "Passable";
    return "Insuffisant";
};
console.log(evaluerNote(15)); // "Bien"

// Retourner un objet littéral : entourer de parenthèses
const creerPoint = (x, y) => ({ x: x, y: y });
// ⚠️ Sans parenthèses, JavaScript pense que {} est le corps de la fonction !
const creerPointErreur = (x, y) => { x: x, y: y }; // ❌ Syntaxe invalide

console.log(creerPoint(3, 5)); // { x: 3, y: 5 }

// Utilisation avec les méthodes de tableau (cas d'usage parfait !)
const nombres = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// map : transformer chaque élément
const doubles = nombres.map(n => n * 2);
console.log(doubles); // [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

// filter : filtrer les éléments
const pairs = nombres.filter(n => n % 2 === 0);
console.log(pairs); // [2, 4, 6, 8, 10]

// reduce : réduire à une seule valeur
const somme = nombres.reduce((acc, n) => acc + n, 0);
console.log(somme); // 55

// Chaîner les méthodes
const resultat = nombres
    .filter(n => n % 2 === 0)    // Garder les pairs : [2, 4, 6, 8, 10]
    .map(n => n * n)              // Les mettre au carré : [4, 16, 36, 64, 100]
    .reduce((acc, n) => acc + n, 0); // Sommer : 220

console.log(resultat); // 220
```

### Différence importante : `this` dans les arrow functions

```javascript
// Dans une fonction classique, 'this' dépend du contexte d'appel
// Dans une arrow function, 'this' est héritée du contexte englobant

// Exemple avec un objet
const minuteur = {
    secondes: 0,
    
    // ❌ Problème avec une fonction classique
    demarrerClassique: function() {
        setInterval(function() {
            this.secondes++; // 'this' NE pointe PAS sur minuteur !
            // this pointe sur le contexte global (window en navigateur)
            console.log(this.secondes); // undefined ou NaN
        }, 1000);
    },
    
    // ✅ Solution avec une arrow function
    demarrerFleche: function() {
        setInterval(() => {
            this.secondes++; // 'this' hérite du contexte de demarrerFleche → minuteur
            console.log(this.secondes); // 1, 2, 3, ...
        }, 1000);
    }
};
```

---

## 5. Paramètres et arguments

```javascript
// Paramètres = noms dans la définition de la fonction
function saluer(prenom, titre) { // prenom et titre sont des PARAMÈTRES
    console.log(`Bonjour, ${titre} ${prenom} !`);
}

// Arguments = valeurs passées lors de l'appel
saluer("Alice", "Mme"); // "Alice" et "Mme" sont des ARGUMENTS

// Trop peu d'arguments → paramètres manquants = undefined
saluer("Bob"); // "Bonjour, undefined Bob !" — titre est undefined

// Trop d'arguments → ignorés
saluer("Charlie", "M.", "extra1", "extra2"); // "Bonjour, M. Charlie !" — les extra sont ignorés

// L'objet 'arguments' (dans les fonctions classiques)
function afficherTout() {
    console.log("Nombre d'arguments :", arguments.length);
    for (let i = 0; i < arguments.length; i++) {
        console.log(`Argument ${i} :`, arguments[i]);
    }
}

afficherTout("a", "b", "c", 1, 2, 3);
// Nombre d'arguments : 6
// Argument 0 : a
// ... etc

// Rest parameters (...) — ES6 — RECOMMANDÉ
function afficherTout2(...args) { // args est un vrai tableau
    console.log("Nombre d'arguments :", args.length);
    args.forEach((arg, i) => console.log(`Argument ${i} :`, arg));
}

afficherTout2("x", "y", "z");

// Mélanger paramètres normaux et rest
function logMessage(niveau, ...messages) {
    const texte = messages.join(" ");
    console.log(`[${niveau.toUpperCase()}] ${texte}`);
}

logMessage("info", "Application", "démarrée", "avec succès");
// [INFO] Application démarrée avec succès

logMessage("erreur", "Fichier non trouvé :", "config.json");
// [ERREUR] Fichier non trouvé : config.json
```

---

## 6. Valeurs de retour

```javascript
// return : arrête la fonction et retourne une valeur

// Fonction sans return → retourne undefined
function sansRetour() {
    let x = 5;
    // Pas de return
}
console.log(sansRetour()); // undefined

// return peut être n'importe quel type
function getTexte() { return "Bonjour"; }           // string
function getNombre() { return 42; }                  // number
function getBoolean() { return true; }               // boolean
function getTableau() { return [1, 2, 3]; }          // array
function getObjet() { return { nom: "Alice" }; }     // object
function getNull() { return null; }                   // null

// return arrête immédiatement la fonction
function verifier(age) {
    if (age < 0) {
        return "Âge invalide"; // Arrête ici si age < 0
    }
    if (age < 18) {
        return "Mineur";       // Arrête ici si age < 18
    }
    return "Majeur";           // Atteint seulement si age >= 18
}

// Retourner plusieurs valeurs via un objet ou tableau
function analyserTexte(texte) {
    const mots = texte.split(" ");
    const caracteres = texte.length;
    const majuscules = texte.split("").filter(c => c >= "A" && c <= "Z").length;
    
    return {                    // Retourner un objet avec plusieurs valeurs
        nombreMots: mots.length,
        nombreCaracteres: caracteres,
        nombreMajuscules: majuscules,
        motLePlusLong: mots.reduce((max, mot) => mot.length > max.length ? mot : max, "")
    };
}

const analyse = analyserTexte("Bonjour tout le Monde JavaScript");
console.log(analyse.nombreMots);      // 5
console.log(analyse.nombreMajuscules); // 3
console.log(analyse.motLePlusLong);    // "JavaScript"
```

---

## 7. Paramètres par défaut

```javascript
// ES6 : valeurs par défaut si l'argument n'est pas fourni

// Ancienne méthode (avant ES6)
function saluerAncien(prenom, message) {
    message = message || "Bonjour"; // Valeur par défaut avec ||
    console.log(`${message}, ${prenom} !`);
}

// ⚠️ Problème : si message = "" (chaîne vide), || retourne "Bonjour"
saluerAncien("Alice", "");
// "Bonjour, Alice !" — pas "", car "" est falsy !

// ✅ Méthode ES6 : paramètres par défaut
function saluer(prenom, message = "Bonjour") {
    console.log(`${message}, ${prenom} !`);
}

saluer("Alice");           // "Bonjour, Alice !"   (message par défaut)
saluer("Bob", "Bonsoir");  // "Bonsoir, Bob !"     (message fourni)
saluer("Charlie", "");     // ", Charlie !"         (chaîne vide fournie)

// Valeurs par défaut complexes
function creerUtilisateur(
    nom,
    role = "utilisateur",
    actif = true,
    dateCreation = new Date().toISOString()
) {
    return { nom, role, actif, dateCreation };
}

console.log(creerUtilisateur("Alice"));
// { nom: "Alice", role: "utilisateur", actif: true, dateCreation: "2024-..." }

console.log(creerUtilisateur("Admin", "admin", true));
// { nom: "Admin", role: "admin", actif: true, dateCreation: "2024-..." }

// Les paramètres par défaut peuvent référencer d'autres paramètres
function creerRect(largeur, hauteur = largeur) { // hauteur = largeur par défaut (carré)
    return { largeur, hauteur, aire: largeur * hauteur };
}

console.log(creerRect(5));     // { largeur: 5, hauteur: 5, aire: 25 } — carré
console.log(creerRect(5, 10)); // { largeur: 5, hauteur: 10, aire: 50 } — rectangle
```

---

## 8. Fonctions récursives

### Explication simple

Une **fonction récursive** est une fonction qui **s'appelle elle-même**. C'est utile pour les problèmes qui peuvent être décomposés en sous-problèmes identiques.

Règles obligatoires pour éviter une récursion infinie :
1. **Cas de base** : une condition qui arrête la récursion
2. **Progrès** : chaque appel doit se rapprocher du cas de base

```javascript
// Exemple 1 : Factorielle
// factorielle(5) = 5 × 4 × 3 × 2 × 1 = 120

function factorielle(n) {
    // Cas de base : arrêter la récursion
    if (n === 0 || n === 1) {
        return 1;
    }
    
    // Appel récursif : n × factorielle(n-1)
    return n * factorielle(n - 1);
}

// Trace d'exécution de factorielle(4) :
// factorielle(4) = 4 × factorielle(3)
//                = 4 × (3 × factorielle(2))
//                = 4 × (3 × (2 × factorielle(1)))
//                = 4 × (3 × (2 × 1))
//                = 4 × (3 × 2)
//                = 4 × 6
//                = 24

console.log(factorielle(0));  // 1
console.log(factorielle(1));  // 1
console.log(factorielle(5));  // 120
console.log(factorielle(10)); // 3628800

// Exemple 2 : Suite de Fibonacci
// fibonacci(n) = fibonacci(n-1) + fibonacci(n-2)
// 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55...

function fibonacci(n) {
    if (n <= 0) return 0;
    if (n === 1) return 1;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

for (let i = 0; i <= 10; i++) {
    process.stdout.write(fibonacci(i) + " ");
}
// 0 1 1 2 3 5 8 13 21 34 55

// ⚠️ fibonacci récursif est très lent pour les grands n !
// Optimisation avec mémoïsation
function fibonacciMemo(n, memo = {}) {
    if (n in memo) return memo[n]; // Résultat déjà calculé
    if (n <= 0) return 0;
    if (n === 1) return 1;
    
    memo[n] = fibonacciMemo(n - 1, memo) + fibonacciMemo(n - 2, memo);
    return memo[n];
}

console.log(fibonacciMemo(40)); // 102334155 — rapide avec mémoïsation !

// Exemple 3 : Compter à rebours
function compterRebours(n) {
    if (n < 0) {
        console.log("Décollage ! 🚀");
        return;
    }
    console.log(n);
    compterRebours(n - 1); // Appel récursif avec n-1
}

compterRebours(5); // 5, 4, 3, 2, 1, 0, Décollage !

// Exemple 4 : Somme récursive d'un tableau
function sommeTableau(tableau) {
    if (tableau.length === 0) return 0; // Cas de base
    return tableau[0] + sommeTableau(tableau.slice(1)); // Premier + reste
}

console.log(sommeTableau([1, 2, 3, 4, 5])); // 15

// Exemple 5 : Parcourir une structure arborescente
const arbre = {
    valeur: 1,
    enfants: [
        {
            valeur: 2,
            enfants: [
                { valeur: 4, enfants: [] },
                { valeur: 5, enfants: [] }
            ]
        },
        {
            valeur: 3,
            enfants: [
                { valeur: 6, enfants: [] }
            ]
        }
    ]
};

function parcourirArbre(noeud, profondeur = 0) {
    const indentation = "  ".repeat(profondeur);
    console.log(`${indentation}→ ${noeud.valeur}`);
    
    for (const enfant of noeud.enfants) {
        parcourirArbre(enfant, profondeur + 1); // Récursion pour chaque enfant
    }
}

parcourirArbre(arbre);
// → 1
//   → 2
//     → 4
//     → 5
//   → 3
//     → 6
```

---

## 9. Portée des variables (Scope)

```javascript
// La portée définit où une variable est accessible

// Portée globale : accessible partout
const variableGlobale = "Je suis globale";

function maFonction() {
    console.log(variableGlobale); // ✅ Accessible dans la fonction
}
maFonction();
console.log(variableGlobale); // ✅ Accessible hors de la fonction

// Portée locale (fonction) : accessible seulement dans la fonction
function autreFonction() {
    const variableLocale = "Je suis locale";
    console.log(variableLocale); // ✅ OK dans la fonction
}
autreFonction();
// console.log(variableLocale); // ❌ ReferenceError — hors scope

// Portée de bloc (let et const) : accessible seulement dans le bloc {}
{
    let variableBloc = "Je suis dans un bloc";
    const constBloc = "Moi aussi";
    console.log(variableBloc); // ✅
}
// console.log(variableBloc); // ❌ ReferenceError

// Shadowing : une variable locale "cache" une variable globale
const x = "global";

function testerShadowing() {
    const x = "local"; // Cache la variable globale x
    console.log(x);    // "local"
}

testerShadowing();
console.log(x); // "global" — la variable globale est inchangée

// Closures (fermetures) — intro
function creerCompteur() {
    let count = 0; // Variable dans la portée de creerCompteur
    
    return function() { // Retourne une fonction (closure)
        count++;        // Accède à 'count' de la portée parente
        return count;
    };
}

const compteur1 = creerCompteur();
const compteur2 = creerCompteur();

console.log(compteur1()); // 1
console.log(compteur1()); // 2
console.log(compteur1()); // 3
console.log(compteur2()); // 1 — indépendant de compteur1 !
console.log(compteur2()); // 2
```

---

## 10. Exercices pratiques

### Exercice 1 — Convertisseur de température

```javascript
// Corrigé
const celsiusVerssFahrenheit = celsius => (celsius * 9/5) + 32;
const fahrenheitVersCelsius = fahrenheit => (fahrenheit - 32) * 5/9;
const celsiusVersKelvin = celsius => celsius + 273.15;

function convertirTemperature(valeur, unite) {
    switch (unite.toLowerCase()) {
        case "c":
            return {
                celsius: valeur,
                fahrenheit: celsiusVerssFahrenheit(valeur).toFixed(2),
                kelvin: celsiusVersKelvin(valeur).toFixed(2)
            };
        case "f":
            const celsius = fahrenheitVersCelsius(valeur);
            return {
                fahrenheit: valeur,
                celsius: celsius.toFixed(2),
                kelvin: celsiusVersKelvin(celsius).toFixed(2)
            };
        default:
            return null;
    }
}

console.log(convertirTemperature(100, "C"));
// { celsius: 100, fahrenheit: "212.00", kelvin: "373.15" }

console.log(convertirTemperature(32, "F"));
// { fahrenheit: 32, celsius: "0.00", kelvin: "273.15" }
```

### Exercice 2 — Validateur de mot de passe

```javascript
// Corrigé
function validerMotDePasse(mdp) {
    const erreurs = [];
    
    if (mdp.length < 8) {
        erreurs.push("Au moins 8 caractères requis");
    }
    if (!/[A-Z]/.test(mdp)) {
        erreurs.push("Au moins une majuscule requise");
    }
    if (!/[a-z]/.test(mdp)) {
        erreurs.push("Au moins une minuscule requise");
    }
    if (!/[0-9]/.test(mdp)) {
        erreurs.push("Au moins un chiffre requis");
    }
    if (!/[!@#$%^&*]/.test(mdp)) {
        erreurs.push("Au moins un caractère spécial (!@#$%^&*) requis");
    }
    
    return {
        valide: erreurs.length === 0,
        force: erreurs.length === 0 ? "Fort" : erreurs.length <= 2 ? "Moyen" : "Faible",
        erreurs: erreurs
    };
}

console.log(validerMotDePasse("abc"));
// { valide: false, force: "Faible", erreurs: [...4 erreurs] }

console.log(validerMotDePasse("MonMotDePasse1!"));
// { valide: true, force: "Fort", erreurs: [] }
```

### Exercice 3 — Puissance récursive

```javascript
// Corrigé : Calculer a^n de façon récursive
function puissance(base, exposant) {
    // Cas de base
    if (exposant === 0) return 1;
    
    // Exposant négatif
    if (exposant < 0) return 1 / puissance(base, -exposant);
    
    // Optimisation : exponentiation rapide
    if (exposant % 2 === 0) {
        const moitie = puissance(base, exposant / 2);
        return moitie * moitie;
    }
    
    return base * puissance(base, exposant - 1);
}

console.log(puissance(2, 10)); // 1024
console.log(puissance(3, 5));  // 243
console.log(puissance(2, -3)); // 0.125
```

---

## 📚 Ressources

- [MDN — Fonctions JavaScript](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Functions)
- [MDN — Arrow Functions](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
- [JavaScript.info — Fonctions](https://fr.javascript.info/function-basics)
- [JavaScript.info — Récursion](https://fr.javascript.info/recursion)

---

**Suite du cours :** [06 — Tableaux et Objets →](../06-arrays-objects/README.md)
