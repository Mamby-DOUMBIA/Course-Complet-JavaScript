# 03 — Bases de JavaScript : Variables, Types et Opérateurs

> **Niveau :** Débutant  
> **Durée estimée :** 4 heures  
> **Prérequis :** Sections 01 et 02

---

## Table des matières

1. [Les variables : var, let, const](#1-les-variables--var-let-const)
2. [Les types de données](#2-les-types-de-données)
3. [Les opérateurs](#3-les-opérateurs)
4. [Conversion de types](#4-conversion-de-types)
5. [Exercices pratiques](#5-exercices-pratiques)

---

## 1. Les variables : var, let, const

### Explication simple

Une **variable** est comme une **boîte avec une étiquette**. Vous mettez quelque chose dans la boîte (une valeur), vous lui donnez un nom (l'étiquette), et vous pouvez ensuite utiliser ce nom pour retrouver ce qui est dedans.

```
┌─────────────────────────────────────────────────┐
│                   MÉMOIRE                        │
│                                                  │
│  ┌──────────────┐   ┌──────────────┐             │
│  │  prénom      │   │     âge      │             │
│  │  ─────────   │   │  ─────────   │             │
│  │  "Alice"     │   │     28       │             │
│  └──────────────┘   └──────────────┘             │
│                                                  │
│  Nom de la variable → Contient une valeur        │
└─────────────────────────────────────────────────┘
```

### Les trois façons de déclarer une variable

JavaScript offre trois mots-clés pour déclarer des variables : `var`, `let`, et `const`.

#### `var` — L'ancienne façon (à éviter)

```javascript
// var — déclaration à l'ancienne mode (ES5 et avant)
var prenom = "Alice";
var age = 28;
var estActif = true;

console.log(prenom); // Alice
console.log(age);    // 28

// PROBLÈME 1 : var peut être re-déclaré sans erreur
var prenom = "Bob"; // Pas d'erreur ! Dangereux
console.log(prenom); // Bob

// PROBLÈME 2 : var a une portée de fonction, pas de bloc
if (true) {
    var messageVar = "Je suis dans un if !";
}
console.log(messageVar); // "Je suis dans un if !" — Accessible dehors !!
// Ceci est un comportement dangereux et inattendu

// PROBLÈME 3 : var est "hoisted" (remontée au sommet)
console.log(nomHoiste); // undefined (pas d'erreur !)
var nomHoiste = "Jean"; // Déclaré APRÈS l'utilisation
// JavaScript "remonte" la déclaration var, mais pas l'affectation
```

> ⚠️ **Ne plus utiliser `var` dans du code moderne.** Utilisez toujours `let` ou `const`.

#### `let` — Pour les variables modifiables

```javascript
// let — variable dont la valeur peut changer
let compteur = 0;
console.log(compteur); // 0

compteur = compteur + 1; // Modifier la valeur
console.log(compteur); // 1

compteur = 100;
console.log(compteur); // 100

// let a une portée de bloc — elle est limitée au {} où elle est déclarée
if (true) {
    let messageLocal = "Je suis local !";
    console.log(messageLocal); // "Je suis local !" ✅
}
// console.log(messageLocal); // ReferenceError ❌ — non accessible ici

// let ne peut pas être re-déclaré dans le même bloc
let nom = "Alice";
// let nom = "Bob"; // SyntaxError ❌ — Impossible de re-déclarer

// Mais la valeur peut être modifiée
nom = "Bob"; // ✅ — Modifier est OK
console.log(nom); // Bob

// Exemples d'utilisation de let
let score = 0;
let positionX = 100;
let positionY = 200;
let estEnJeu = true;
let vitesse = 5.5;

// Dans une boucle (cas d'utilisation typique)
for (let i = 0; i < 5; i++) {
    console.log(`Itération ${i}`);
}
// i n'est pas accessible ici car elle est limitée à la boucle
```

#### `const` — Pour les constantes (valeurs qui ne changent pas)

```javascript
// const — valeur qui ne peut PAS être modifiée
const PI = 3.14159265358979;
const VITESSE_LUMIERE = 299792458; // m/s
const NOM_APP = "MonApplication";
const VERSION = "1.0.0";

console.log(PI);              // 3.14159265358979
console.log(VITESSE_LUMIERE); // 299792458

// Tentative de modification — ERREUR !
// PI = 3.14; // TypeError: Assignment to constant variable

// IMPORTANT : const empêche la réaffectation, mais PAS la mutation
// Pour les objets et tableaux, le contenu peut changer !
const personne = { nom: "Alice", age: 28 };
// personne = { nom: "Bob" }; // TypeError ❌ — Réaffectation impossible

// Mais on peut modifier les propriétés de l'objet
personne.nom = "Charlie"; // ✅ — Modifier une propriété est OK
personne.ville = "Paris";  // ✅ — Ajouter une propriété est OK
console.log(personne); // { nom: "Charlie", age: 28, ville: "Paris" }

// Même chose pour les tableaux
const couleurs = ["rouge", "vert", "bleu"];
// couleurs = ["jaune"]; // TypeError ❌
couleurs.push("jaune"); // ✅ — Ajouter un élément est OK
console.log(couleurs); // ["rouge", "vert", "bleu", "jaune"]
```

### Quand utiliser `let` vs `const` ?

```javascript
// ✅ Règle d'or : Utilisez TOUJOURS const par défaut
// N'utilisez let QUE si vous savez que la valeur va changer

// ✅ const pour les valeurs qui ne changent pas
const MAX_UTILISATEURS = 100;
const URL_API = "https://api.example.com";
const COULEUR_PRINCIPALE = "#3498db";

// ✅ let pour les valeurs qui changent
let indexCourant = 0;
let messageErreur = "";
let estCharge = false;

// Exemples concrets
function calculerTotalPanier(articles) {
    const TVA = 0.20;           // const — la TVA ne change pas dans cette fonction
    let total = 0;              // let — le total va augmenter

    for (const article of articles) {  // const dans un for...of ✅
        total += article.prix;
    }

    const totalTTC = total * (1 + TVA); // const — calculé une seule fois
    return totalTTC;
}
```

### Tableau de comparaison

| Aspect | `var` | `let` | `const` |
|--------|-------|-------|---------|
| Portée | Fonction | Bloc `{}` | Bloc `{}` |
| Peut être re-déclaré | ✅ Oui | ❌ Non | ❌ Non |
| Peut être modifié | ✅ Oui | ✅ Oui | ❌ Non |
| Hoisting | ✅ Oui (undefined) | ❌ Non (TDZ) | ❌ Non (TDZ) |
| À utiliser | ❌ Jamais | ✅ Parfois | ✅ Par défaut |

> TDZ = Temporal Dead Zone — accéder à `let`/`const` avant sa déclaration lève une erreur.

### Règles de nommage des variables

```javascript
// ✅ Noms valides
let prenom = "Alice";
let nombreDeProduits = 5;
let estActif = true;
let $element = document.getElementById("btn"); // Le $ est autorisé
let _valeurPrivee = 42;                        // Le _ est autorisé
let camelCase = "convention standard";         // camelCase recommandé

// ✅ Convention camelCase (standard JavaScript)
let nomComplet = "Alice Dupont";
let dateDeNaissance = "1995-03-15";
let nombreMaximumDeTentatives = 3;

// ❌ Noms invalides — provoqueront des erreurs
// let 1variable = 5;      // Commence par un chiffre
// let mon-prenom = "Bob"; // Contient un tiret
// let class = "avancé";   // "class" est un mot réservé

// ❌ À éviter (légal mais mauvais style)
let x = "Alice";           // Pas descriptif
let temp = 42;             // Ambigu
let data = { ... };        // Trop générique

// ✅ Conventions par cas d'usage
const MAX_RETRY = 3;           // Constantes en SCREAMING_SNAKE_CASE
class MonUtilisateur { }       // Classes en PascalCase
function calculerTotal() { }   // Fonctions en camelCase
let compteurClics = 0;         // Variables en camelCase
```

---

## 2. Les types de données

JavaScript possède **8 types de données** : 7 types primitifs et 1 type objet.

### Les 7 types primitifs

#### 1. `number` — Les nombres

En JavaScript, il n'y a qu'un seul type pour tous les nombres (entiers et décimaux).

```javascript
// Nombres entiers
let age = 28;
let annee = 2024;
let temperature = -5;
let zero = 0;

// Nombres décimaux
let prix = 19.99;
let pi = 3.14159;
let taux = 0.05;

// Notation scientifique
let tresMandGrand = 1e6;     // 1 000 000
let tresSmall = 1e-6;        // 0.000001

// Valeurs spéciales
let infini = Infinity;        // 1 / 0
let negatifInfini = -Infinity; // -1 / 0
let pasUnNombre = NaN;        // Not a Number (résultat invalide)

// NaN est contagieux
console.log(NaN + 5);         // NaN
console.log(NaN * 100);       // NaN
console.log(typeof NaN);      // "number" (oui, NaN est de type number !)

// Vérifier si c'est NaN
console.log(isNaN(NaN));      // true
console.log(isNaN(42));       // false
console.log(isNaN("bonjour")); // true (car "bonjour" ne peut pas être converti en nombre)
console.log(Number.isNaN(NaN)); // true (plus précis)
console.log(Number.isNaN("bonjour")); // false (plus précis)

// Limites des nombres JavaScript
console.log(Number.MAX_SAFE_INTEGER); // 9007199254740991 (2^53 - 1)
console.log(Number.MIN_SAFE_INTEGER); // -9007199254740991
console.log(Number.MAX_VALUE);        // 1.7976931348623157e+308

// Problème célèbre des nombres flottants
console.log(0.1 + 0.2);        // 0.30000000000000004 (pas 0.3 !)
console.log(0.1 + 0.2 === 0.3); // false !!!
// Solution : utiliser toFixed() ou comparer avec une tolérance
console.log((0.1 + 0.2).toFixed(1) === "0.3"); // true
console.log(Math.abs(0.1 + 0.2 - 0.3) < 1e-10); // true

// Opérations mathématiques
console.log(10 + 3);   // 13
console.log(10 - 3);   // 7
console.log(10 * 3);   // 30
console.log(10 / 3);   // 3.3333333333333335
console.log(10 % 3);   // 1 (reste de la division)
console.log(10 ** 3);  // 1000 (puissance, ES2016)

// L'objet Math
console.log(Math.round(4.6));   // 5 (arrondit à l'entier le plus proche)
console.log(Math.floor(4.9));   // 4 (arrondit vers le bas)
console.log(Math.ceil(4.1));    // 5 (arrondit vers le haut)
console.log(Math.abs(-7));      // 7 (valeur absolue)
console.log(Math.sqrt(16));     // 4 (racine carrée)
console.log(Math.pow(2, 8));    // 256 (puissance)
console.log(Math.max(5, 10, 3)); // 10 (maximum)
console.log(Math.min(5, 10, 3)); // 3 (minimum)
console.log(Math.random());     // Nombre aléatoire entre 0 (inclus) et 1 (exclus)
```

#### 2. `string` — Les chaînes de caractères

```javascript
// Trois façons de créer des chaînes

// 1. Guillemets simples (apostrophes)
let prenom = 'Alice';
let phrase1 = 'Il fait beau aujourd\'hui.'; // Échapper l'apostrophe avec \

// 2. Guillemets doubles
let nom = "Dupont";
let phrase2 = "Il dit \"Bonjour !\""; // Échapper les guillemets avec \

// 3. Backticks / Template literals (ES6) — RECOMMANDÉ
let ville = `Paris`;
let message = `Bonjour ${prenom} ${nom}, vous êtes à ${ville}.`;
console.log(message); // Bonjour Alice Dupont, vous êtes à Paris.

// Template literals peuvent contenir des expressions
const a = 5;
const b = 10;
console.log(`La somme de ${a} et ${b} est ${a + b}.`); // La somme de 5 et 10 est 15.
console.log(`${a} × ${b} = ${a * b}`); // 5 × 10 = 50

// Template literals peuvent être sur plusieurs lignes
const poeme = `
Roses are red,
Violets are blue,
JavaScript is awesome,
And so are you!
`;
console.log(poeme);

// Propriétés et méthodes des chaînes
const texte = "Bonjour le monde !";

// Longueur
console.log(texte.length); // 18

// Accéder à un caractère
console.log(texte[0]);           // "B" (premier caractère, index 0)
console.log(texte[7]);           // "l"
console.log(texte[texte.length - 1]); // "!" (dernier caractère)

// Méthodes de recherche
console.log(texte.includes("monde"));    // true
console.log(texte.startsWith("Bonjour")); // true
console.log(texte.endsWith("!"));         // true
console.log(texte.indexOf("le"));         // 8 (position de "le")
console.log(texte.indexOf("xyz"));        // -1 (non trouvé)

// Méthodes de transformation
console.log(texte.toUpperCase()); // "BONJOUR LE MONDE !"
console.log(texte.toLowerCase()); // "bonjour le monde !"
console.log(texte.trim());        // Supprime les espaces au début et à la fin
console.log("  espaces  ".trim()); // "espaces"
console.log(texte.replace("monde", "JavaScript")); // "Bonjour le JavaScript !"
console.log(texte.replaceAll("o", "0")); // "B0nj0ur le m0nde !"

// Méthodes d'extraction
console.log(texte.slice(8, 16));    // "le monde" (du caractère 8 au 15)
console.log(texte.substring(8, 16)); // "le monde"
console.log(texte.slice(-7));        // "monde !" (7 derniers caractères)

// Diviser une chaîne
const csvLine = "Alice,28,Paris,Ingénieure";
const parties = csvLine.split(",");
console.log(parties); // ["Alice", "28", "Paris", "Ingénieure"]
console.log(parties[0]); // "Alice"

// Joindre un tableau en chaîne
const mots = ["Bonjour", "monde"];
console.log(mots.join(" "));  // "Bonjour monde"
console.log(mots.join("-"));  // "Bonjour-monde"

// Répéter une chaîne
console.log("Ha".repeat(3)); // "HaHaHa"

// Remplir une chaîne
console.log("5".padStart(3, "0")); // "005" (utile pour les nombres)
console.log("5".padEnd(3, "0"));   // "500"

// Séquences d'échappement
console.log("Ligne 1\nLigne 2");  // Retour à la ligne
console.log("Col1\tCol2\tCol3");  // Tabulation
console.log("Un backslash : \\"); // Backslash littéral
console.log("\"Entre guillemets\""); // Guillemets dans une chaîne
```

#### 3. `boolean` — Les booléens (vrai ou faux)

```javascript
// Boolean — seulement deux valeurs possibles
let estActif = true;
let estSupprime = false;
let estConnecte = true;
let aPayé = false;

// Les booléens viennent souvent de comparaisons
let age = 20;
let estMajeur = age >= 18;
console.log(estMajeur); // true

let score = 85;
let aReussi = score >= 60;
console.log(aReussi); // true

// Valeurs "truthy" et "falsy"
// JavaScript considère certaines valeurs comme "fausses" (falsy) :
// - false
// - 0
// - "" (chaîne vide)
// - null
// - undefined
// - NaN

// TOUT LE RESTE est considéré comme "vrai" (truthy)

// Exemples de valeurs falsy
if (0) { console.log("0 est truthy"); }        // N'affiche rien (falsy)
if ("") { console.log("'' est truthy"); }      // N'affiche rien (falsy)
if (null) { console.log("null est truthy"); }  // N'affiche rien (falsy)

// Exemples de valeurs truthy
if (1) { console.log("1 est truthy"); }        // Affiche !
if ("a") { console.log("'a' est truthy"); }    // Affiche !
if ([]) { console.log("[] est truthy"); }      // Affiche ! (tableau vide = truthy)
if ({}) { console.log("{} est truthy"); }      // Affiche ! (objet vide = truthy)

// Convertir en boolean
console.log(Boolean(0));         // false
console.log(Boolean(""));        // false
console.log(Boolean(null));      // false
console.log(Boolean(undefined)); // false
console.log(Boolean(NaN));       // false
console.log(Boolean(1));         // true
console.log(Boolean("hello"));   // true
console.log(Boolean([]));        // true
console.log(Boolean({}));        // true

// Double négation pour convertir en boolean (astuce courante)
console.log(!!0);         // false
console.log(!!1);         // true
console.log(!!"");        // false
console.log(!!"texte");   // true
```

#### 4. `null` — L'absence intentionnelle de valeur

```javascript
// null représente une valeur intentionnellement absente
let utilisateurConnecte = null; // Pas encore connecté
let selectionActuelle = null;   // Rien n'est sélectionné
let donnees = null;             // Pas encore chargées

// null vs undefined
console.log(null === undefined);  // false (types différents)
console.log(null == undefined);   // true (égalité lâche)
console.log(typeof null);         // "object" (bug historique de JS !)

// Utilisation typique : état initial avant une opération
let utilisateur = null;

function chargerUtilisateur(id) {
    // Simuler un chargement
    if (id === 1) {
        return { nom: "Alice", role: "admin" };
    }
    return null; // Utilisateur non trouvé
}

utilisateur = chargerUtilisateur(1);
if (utilisateur !== null) {
    console.log(`Bienvenue, ${utilisateur.nom} !`);
} else {
    console.log("Utilisateur non trouvé.");
}
```

#### 5. `undefined` — Variable non initialisée

```javascript
// undefined = variable déclarée mais sans valeur assignée
let maVariable;
console.log(maVariable); // undefined
console.log(typeof maVariable); // "undefined"

// Une fonction sans return retourne undefined
function sanRetour() {
    let x = 5;
    // Pas de return
}
console.log(sanRetour()); // undefined

// Accéder à une propriété inexistante
const objet = { nom: "Alice" };
console.log(objet.age);      // undefined (propriété inexistante)
console.log(objet.adresse);  // undefined

// Paramètre non fourni
function saluer(prenom) {
    console.log(`Bonjour ${prenom}`);
}
saluer();           // "Bonjour undefined" (prenom n'est pas passé)
saluer("Bob");      // "Bonjour Bob"

// Différence avec null
let a = null;      // Vous avez EXPLICITEMENT dit "pas de valeur"
let b;             // Vous n'avez RIEN assigné — undefined par défaut
console.log(a);    // null
console.log(b);    // undefined
```

#### 6. `symbol` — Identifiants uniques (avancé)

```javascript
// Symbol crée un identifiant unique (ES6)
const sym1 = Symbol("description");
const sym2 = Symbol("description");

console.log(sym1 === sym2); // false — chaque Symbol est unique !
console.log(typeof sym1);   // "symbol"

// Utilisation principale : clés de propriétés privées
const ID = Symbol("id");
const utilisateur = {
    [ID]: 12345,          // Clé symbol — "privée"
    nom: "Alice"
};

console.log(utilisateur[ID]);  // 12345
console.log(utilisateur.nom);  // "Alice"
console.log(Object.keys(utilisateur)); // ["nom"] — ID symbol non visible !
```

#### 7. `bigint` — Grands entiers (ES2020)

```javascript
// BigInt pour les nombres entiers très grands
const grandNombre = 9007199254740991n;  // Le 'n' à la fin indique BigInt
const encoreGrandNombre = BigInt("123456789012345678901234567890");

console.log(grandNombre + 1n); // 9007199254740992n
console.log(typeof grandNombre); // "bigint"

// BigInt et Number ne peuvent pas être mélangés directement
// console.log(grandNombre + 1); // TypeError !
console.log(grandNombre + BigInt(1)); // OK
```

### Le type `object` (non-primitif)

```javascript
// Tout ce qui n'est pas primitif est un objet en JavaScript
// Objets, tableaux, fonctions, dates, regexp...

const personne = { nom: "Alice", age: 28 }; // Objet simple
const couleurs = ["rouge", "vert", "bleu"]; // Tableau (aussi un objet)
const maintenant = new Date();               // Objet Date
const regex = /[0-9]+/;                     // Expression régulière

console.log(typeof personne);  // "object"
console.log(typeof couleurs);  // "object"
console.log(typeof null);      // "object" (bug historique !)
console.log(typeof maintenant); // "object"

// Pour distinguer un tableau d'un objet
console.log(Array.isArray(couleurs)); // true
console.log(Array.isArray(personne)); // false
```

### L'opérateur `typeof`

```javascript
// typeof retourne le type d'une valeur sous forme de chaîne
console.log(typeof 42);          // "number"
console.log(typeof 3.14);        // "number"
console.log(typeof NaN);         // "number" (!)
console.log(typeof "bonjour");   // "string"
console.log(typeof true);        // "boolean"
console.log(typeof false);       // "boolean"
console.log(typeof undefined);   // "undefined"
console.log(typeof null);        // "object" (bug historique de JS !)
console.log(typeof {});          // "object"
console.log(typeof []);          // "object"
console.log(typeof function(){}); // "function"
console.log(typeof Symbol());    // "symbol"
console.log(typeof 42n);         // "bigint"
```

---

## 3. Les opérateurs

### Opérateurs arithmétiques

```javascript
let a = 10;
let b = 3;

// Opérateurs de base
console.log(a + b);   // 13 — Addition
console.log(a - b);   // 7  — Soustraction
console.log(a * b);   // 30 — Multiplication
console.log(a / b);   // 3.3333... — Division
console.log(a % b);   // 1  — Modulo (reste de la division)
console.log(a ** b);  // 1000 — Exponentiation (ES2016)

// Opérateurs d'incrémentation et de décrémentation
let compteur = 5;

compteur++;             // Incrémentation après (post-increment)
console.log(compteur);  // 6

compteur--;             // Décrémentation après (post-decrement)
console.log(compteur);  // 5

++compteur;             // Incrémentation avant (pre-increment)
console.log(compteur);  // 6

// Différence entre post et pre-increment
let x = 5;
console.log(x++); // Affiche 5, PUIS incrémente (x vaut maintenant 6)
console.log(x);   // 6

let y = 5;
console.log(++y); // Incrémente PUIS affiche (y vaut maintenant 6, affiche 6)
console.log(y);   // 6

// Opérateurs d'affectation combinés
let nombre = 10;

nombre += 5;   // nombre = nombre + 5 → 15
nombre -= 3;   // nombre = nombre - 3 → 12
nombre *= 2;   // nombre = nombre * 2 → 24
nombre /= 4;   // nombre = nombre / 4 → 6
nombre %= 4;   // nombre = nombre % 4 → 2
nombre **= 3;  // nombre = nombre ** 3 → 8
```

### Opérateurs de comparaison

```javascript
let a = 5;
let b = 10;
let c = "5";

// Comparaisons (retournent un boolean)
console.log(a < b);   // true  — inférieur
console.log(a > b);   // false — supérieur
console.log(a <= b);  // true  — inférieur ou égal
console.log(a >= b);  // false — supérieur ou égal

// Égalité stricte (===) vs égalité lâche (==)
// ⭐ TOUJOURS utiliser === en JavaScript moderne

// === : compare la valeur ET le type
console.log(5 === 5);    // true  — même valeur, même type (number)
console.log(5 === "5");  // false — même valeur, types différents !
console.log(5 === 5.0);  // true

// == : compare la valeur en convertissant les types (DANGEREUX)
console.log(5 == 5);    // true
console.log(5 == "5");  // true  — dangereusement vrai !
console.log(0 == false); // true !
console.log(1 == true);  // true !
console.log("" == false); // true !
console.log(null == undefined); // true !

// !== : inégalité stricte (toujours préférer)
console.log(5 !== 10);   // true
console.log(5 !== "5");  // true (types différents)
console.log(5 !== 5);    // false

// != : inégalité lâche (à éviter)
console.log(5 != "5");   // false (conversion de type → même valeur)

// Comparaisons de chaînes (comparaison lexicographique)
console.log("apple" < "banana"); // true (a vient avant b)
console.log("Alice" < "alice");  // true (majuscules avant minuscules)
console.log("Z" < "a");          // true (les majuscules ont des codes ASCII plus faibles)
```

### Opérateurs logiques

```javascript
// ET logique (&&) — vrai seulement si les deux sont vrais
console.log(true && true);   // true
console.log(true && false);  // false
console.log(false && true);  // false
console.log(false && false); // false

// OU logique (||) — vrai si au moins un est vrai
console.log(true || true);   // true
console.log(true || false);  // true
console.log(false || true);  // true
console.log(false || false); // false

// NON logique (!) — inverse
console.log(!true);          // false
console.log(!false);         // true

// Applications pratiques
const age = 25;
const aUneCarteBlanche = true;

// Vérifier plusieurs conditions
const peutAcheterAlcool = age >= 18 && aUneCarteBlanche;
console.log(peutAcheterAlcool); // true

// L'utilisateur peut utiliser la fonctionnalité premium OU être admin
const estPremium = false;
const estAdmin = true;
const aAcces = estPremium || estAdmin;
console.log(aAcces); // true

// Court-circuit (short-circuit evaluation)
// && s'arrête dès qu'il trouve false
// || s'arrête dès qu'il trouve true

// Utilisation pratique du &&
let utilisateur = { nom: "Alice", adresse: null };
// Si utilisateur.adresse est null, utilateur.adresse.ville provoquerait une erreur
// Avec &&, on vérifie d'abord si adresse existe
const ville = utilisateur.adresse && utilisateur.adresse.ville;
console.log(ville); // null (pas d'erreur !)

// Utilisation pratique du || pour les valeurs par défaut
const prenom = "" || "Inconnu";    // "" est falsy → retourne "Inconnu"
console.log(prenom); // "Inconnu"

const port = undefined || 3000;    // undefined est falsy → retourne 3000
console.log(port); // 3000

// ⚠️ Attention : || retourne la première valeur truthy
// 0, "", false seront ignorés même s'ils sont intentionnels
const score = 0;
const affichage = score || "Pas de score"; // Problème : 0 est falsy !
console.log(affichage); // "Pas de score" (même si 0 est un score valide !)

// Solution : l'opérateur Nullish Coalescing (??) — ES2020
// ?? retourne la valeur de droite seulement si la gauche est null ou undefined
const scoreOK = 0 ?? "Pas de score";
console.log(scoreOK); // 0 ✅ (car 0 n'est ni null ni undefined)

const nomOK = null ?? "Inconnu";
console.log(nomOK); // "Inconnu" ✅ (null → valeur par défaut)
```

### L'opérateur ternaire

```javascript
// Syntaxe : condition ? valeurSiVrai : valeurSiFaux
const age = 20;
const statut = age >= 18 ? "majeur" : "mineur";
console.log(statut); // "majeur"

// Équivalent avec if/else
let statut2;
if (age >= 18) {
    statut2 = "majeur";
} else {
    statut2 = "mineur";
}

// Exemples pratiques
const heures = 14;
const periodeDuJour = heures < 12 ? "matin" : heures < 18 ? "après-midi" : "soir";
console.log(periodeDuJour); // "après-midi"

// Dans les templates
const stock = 3;
const message = `Il reste ${stock} ${stock > 1 ? "articles" : "article"}.`;
console.log(message); // "Il reste 3 articles."
```

---

## 4. Conversion de types

### Conversion explicite (vous la demandez)

```javascript
// Convertir en nombre
console.log(Number("42"));        // 42
console.log(Number("3.14"));      // 3.14
console.log(Number(""));          // 0
console.log(Number(true));        // 1
console.log(Number(false));       // 0
console.log(Number(null));        // 0
console.log(Number(undefined));   // NaN
console.log(Number("abc"));       // NaN

// parseInt et parseFloat pour les chaînes
console.log(parseInt("42px"));    // 42 (ignore le texte après)
console.log(parseFloat("3.14em")); // 3.14
console.log(parseInt("0xFF", 16)); // 255 (base 16 hexadécimale)
console.log(parseInt("abc"));      // NaN

// Convertir en chaîne
console.log(String(42));          // "42"
console.log(String(3.14));        // "3.14"
console.log(String(true));        // "true"
console.log(String(null));        // "null"
console.log(String(undefined));   // "undefined"
console.log((42).toString());     // "42"
console.log((255).toString(16));  // "ff" (hexadécimal)
console.log((8).toString(2));     // "1000" (binaire)

// Convertir en boolean
console.log(Boolean(1));          // true
console.log(Boolean(0));          // false
console.log(Boolean("texte"));    // true
console.log(Boolean(""));         // false
console.log(Boolean(null));       // false
console.log(Boolean(undefined));  // false
console.log(Boolean({}));         // true (objet vide = truthy !)
console.log(Boolean([]));         // true (tableau vide = truthy !)
```

### Conversion implicite (automatique — ATTENTION)

```javascript
// JavaScript convertit automatiquement les types — parfois de façon surprenante !

// Concaténation vs addition
console.log(1 + 2);        // 3   — addition numérique
console.log("1" + 2);      // "12" — concaténation de chaînes !
console.log(1 + "2");      // "12" — concaténation !
console.log(1 + 2 + "3");  // "33" — 1+2=3, puis 3+"3"="33"
console.log("1" + 2 + 3);  // "123" — "1"+"2"="12", puis "12"+3="123"

// Les autres opérateurs convertissent en nombre
console.log("10" - 5);   // 5   — soustraction numérique
console.log("10" * 2);   // 20  — multiplication numérique
console.log("10" / 2);   // 5   — division numérique
console.log("10" % 3);   // 1   — modulo numérique

// Comparaisons avec conversion
console.log("5" > 3);    // true  (conversion numérique)
console.log("5" > "30"); // true  (comparaison lexicographique !)
// "5" > "30" car "5" vient après "3" dans l'alphabet ASCII

// Les erreurs de débutants
console.log([] + []);    // "" (deux tableaux vides concaténés)
console.log({} + []);    // "[object Object]" ou 0 selon le contexte
console.log([] + {});    // "[object Object]"

// 💡 Conseil : Toujours convertir explicitement pour éviter les surprises
const input = "42"; // Vient d'un formulaire HTML (toujours une chaîne)
const nombre = Number(input); // Conversion explicite
const resultat = nombre + 10; // 52 (et non "4210")
```

---

## 5. Exercices pratiques

### Exercice 1 — Variables et types

**Consigne :** Déclarez des variables pour représenter un profil utilisateur complet.

```javascript
// Votre solution :
const ID_UTILISATEUR = 1001;
const NOM = "Dupont";
const PRENOM = "Marie";
let age = 32;
let email = "marie.dupont@example.com";
let estAbonne = true;
let solde = 149.99;
let derniereConnexion = new Date("2024-01-15");
let bio = null; // Pas encore renseignée

// Afficher toutes les infos
console.log(`=== Profil de ${PRENOM} ${NOM} ===`);
console.log(`ID: ${ID_UTILISATEUR}`);
console.log(`Âge: ${age} ans`);
console.log(`Email: ${email}`);
console.log(`Abonné: ${estAbonne ? "Oui" : "Non"}`);
console.log(`Solde: ${solde.toFixed(2)}€`);
console.log(`Dernière connexion: ${derniereConnexion.toLocaleDateString('fr-FR')}`);
console.log(`Bio: ${bio ?? "Non renseignée"}`);
```

### Exercice 2 — Calculatrice de TVA

**Consigne :** Calculez le prix TTC pour différents taux de TVA.

```javascript
// Données d'entrée
const prixHT = 250;
const TVA_NORMALE = 0.20;    // 20%
const TVA_REDUITE = 0.055;   // 5.5%
const TVA_INTERMEDIAIRE = 0.10; // 10%

// Calculs
const prixTTC_Normal = prixHT * (1 + TVA_NORMALE);
const prixTTC_Reduit = prixHT * (1 + TVA_REDUITE);
const prixTTC_Inter = prixHT * (1 + TVA_INTERMEDIAIRE);

// Affichage formaté
const formater = montant => `${montant.toFixed(2)}€`;

console.log(`Prix HT : ${formater(prixHT)}`);
console.log(`TVA 20%  : ${formater(prixHT * TVA_NORMALE)} → TTC : ${formater(prixTTC_Normal)}`);
console.log(`TVA 5.5% : ${formater(prixHT * TVA_REDUITE)} → TTC : ${formater(prixTTC_Reduit)}`);
console.log(`TVA 10%  : ${formater(prixHT * TVA_INTERMEDIAIRE)} → TTC : ${formater(prixTTC_Inter)}`);
```

### Exercice 3 — Vérifications de types

**Consigne :** Écrivez une fonction qui vérifie le type d'une valeur et retourne une description.

```javascript
function analyserValeur(valeur) {
    const type = typeof valeur;
    let description = "";
    
    if (valeur === null) {
        description = "null (absence intentionnelle de valeur)";
    } else if (valeur === undefined) {
        description = "undefined (variable non initialisée)";
    } else if (type === "number") {
        if (isNaN(valeur)) {
            description = "NaN (résultat de calcul invalide)";
        } else if (!isFinite(valeur)) {
            description = "Infini";
        } else if (Number.isInteger(valeur)) {
            description = `Nombre entier : ${valeur}`;
        } else {
            description = `Nombre décimal : ${valeur}`;
        }
    } else if (type === "string") {
        description = `Chaîne de ${valeur.length} caractère(s) : "${valeur}"`;
    } else if (type === "boolean") {
        description = `Booléen : ${valeur}`;
    } else if (Array.isArray(valeur)) {
        description = `Tableau de ${valeur.length} élément(s)`;
    } else if (type === "object") {
        description = `Objet avec ${Object.keys(valeur).length} propriété(s)`;
    } else {
        description = `Type : ${type}`;
    }
    
    return description;
}

// Tests
console.log(analyserValeur(42));           // "Nombre entier : 42"
console.log(analyserValeur(3.14));         // "Nombre décimal : 3.14"
console.log(analyserValeur("bonjour"));    // "Chaîne de 7 caractères : "bonjour""
console.log(analyserValeur(true));         // "Booléen : true"
console.log(analyserValeur(null));         // "null (absence intentionnelle de valeur)"
console.log(analyserValeur(undefined));    // "undefined (variable non initialisée)"
console.log(analyserValeur([1, 2, 3]));    // "Tableau de 3 élément(s)"
console.log(analyserValeur({a: 1, b: 2})); // "Objet avec 2 propriété(s)"
console.log(analyserValeur(NaN));          // "NaN (résultat de calcul invalide)"
```

---

## 📚 Ressources

- [MDN — Types et structures de données JavaScript](https://developer.mozilla.org/fr/docs/Web/JavaScript/Data_structures)
- [MDN — Opérateurs JavaScript](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Operators)
- [JavaScript.info — Types de données](https://fr.javascript.info/types)

---

**Suite du cours :** [04 — Structures de contrôle →](../04-control-structures/README.md)
