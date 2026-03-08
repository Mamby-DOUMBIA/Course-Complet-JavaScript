# 13 — JavaScript Avancé

> **Niveau :** Avancé → Expert  
> **Durée estimée :** 6 heures  
> **Prérequis :** Toutes les sections précédentes

---

## Table des matières

1. [Closures (Fermetures)](#1-closures-fermetures)
2. [Hoisting](#2-hoisting)
3. [Scope (Portée)](#3-scope-portée)
4. [Le mot-clé `this`](#4-le-mot-clé-this)
5. [Destructuring avancé](#5-destructuring-avancé)
6. [Spread et Rest Operators](#6-spread-et-rest-operators)
7. [Iterators et Generators](#7-iterators-et-generators)
8. [Proxy et Reflect](#8-proxy-et-reflect)
9. [Exercices pratiques](#9-exercices-pratiques)

---

## 1. Closures (Fermetures)

### Définition et principe

Une **closure** est une fonction qui **se souvient** de son environnement lexical (les variables de la portée englobante) même après que cette portée a disparu.

```javascript
// Exemple fondamental
function creerFonction() {
    const message = "Bonjour depuis la closure !"; // Variable locale

    function afficher() {
        // afficher() "ferme" sur la variable 'message'
        // même après que creerFonction() a terminé son exécution
        console.log(message);
    }

    return afficher; // On retourne la fonction, pas le résultat
}

const maFonction = creerFonction(); // creerFonction() est terminée
maFonction(); // "Bonjour depuis la closure !" — message est toujours accessible !

// Comment c'est possible ?
// Quand afficher() est créée, elle capture une RÉFÉRENCE vers le scope
// de creerFonction(). Même après que creerFonction() retourne,
// ce scope reste en mémoire tant qu'afficher() y fait référence.

// ─────────────────────────────────────────────────────────────────
// Cas d'utilisation 1 : Compteur encapsulé
function creerCompteur(debut = 0, pas = 1) {
    let valeur = debut; // Variable privée capturée

    return {
        incrementer() { valeur += pas; return valeur; },
        decrementer() { valeur -= pas; return valeur; },
        reinitialiser() { valeur = debut; return valeur; },
        get valeurActuelle() { return valeur; }
    };
}

const compteur1 = creerCompteur(0, 1);
const compteur2 = creerCompteur(100, 5);

console.log(compteur1.incrementer()); // 1
console.log(compteur1.incrementer()); // 2
console.log(compteur1.incrementer()); // 3

console.log(compteur2.incrementer()); // 105
console.log(compteur2.incrementer()); // 110

// Chaque compteur a sa propre variable 'valeur' — indépendants !
console.log(compteur1.valeurActuelle); // 3
console.log(compteur2.valeurActuelle); // 110

// ─────────────────────────────────────────────────────────────────
// Cas d'utilisation 2 : Mémoïsation (mise en cache des résultats)
function memoiser(fn) {
    const cache = new Map(); // Le cache est capturé dans la closure

    return function(...args) {
        const cle = JSON.stringify(args);

        if (cache.has(cle)) {
            console.log(`⚡ Cache hit pour [${args}]`);
            return cache.get(cle);
        }

        console.log(`🔄 Calcul pour [${args}]`);
        const resultat = fn(...args);
        cache.set(cle, resultat);
        return resultat;
    };
}

// Fibonacci naïf (très lent sans mémoïsation)
const fibNaif = n => n <= 1 ? n : fibNaif(n - 1) + fibNaif(n - 2);

// Fibonacci mémoïsé
const fibMemo = memoiser(function fib(n) {
    if (n <= 1) return n;
    return fibMemo(n - 1) + fibMemo(n - 2);
});

console.time("fib(30)");
console.log(fibMemo(30)); // 832040
console.timeEnd("fib(30)"); // Très rapide !

console.log(fibMemo(30)); // Depuis le cache ⚡

// ─────────────────────────────────────────────────────────────────
// Cas d'utilisation 3 : Currification (Currying)
function multiplier(a) {
    return function(b) { // Closure sur 'a'
        return a * b;
    };
}

const doubler = multiplier(2);  // Closure : a = 2
const tripler = multiplier(3);  // Closure : a = 3
const decupler = multiplier(10); // Closure : a = 10

console.log(doubler(5));   // 10
console.log(tripler(5));   // 15
console.log(decupler(5));  // 50

// Currying générique
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn(...args);
        }
        return function(...autresArgs) {
            return curried(...args, ...autresArgs);
        };
    };
}

const add = curry((a, b, c) => a + b + c);

console.log(add(1)(2)(3));     // 6
console.log(add(1, 2)(3));     // 6
console.log(add(1)(2, 3));     // 6
console.log(add(1, 2, 3));     // 6

// ─────────────────────────────────────────────────────────────────
// Erreur classique : closures dans des boucles
// ❌ Problème avec var
for (var i = 0; i < 3; i++) {
    setTimeout(function() {
        console.log(i); // Affiche 3, 3, 3 (pas 0, 1, 2 !)
    }, 100);
}
// Pourquoi ? var est partagée par toutes les closures.
// Quand le timeout s'exécute, la boucle est finie et i = 3.

// ✅ Solution 1 : let (portée de bloc)
for (let j = 0; j < 3; j++) {
    setTimeout(function() {
        console.log(j); // Affiche 0, 1, 2 ✅
    }, 100);
}
// Pourquoi ? Chaque itération crée un nouveau binding pour j.

// ✅ Solution 2 : IIFE (Immediately Invoked Function Expression)
for (var k = 0; k < 3; k++) {
    (function(valeurK) { // Capture la valeur actuelle de k
        setTimeout(function() {
            console.log(valeurK); // 0, 1, 2 ✅
        }, 100);
    })(k);
}
```

---

## 2. Hoisting

### Comment JavaScript "remonte" les déclarations

Le **hoisting** est le mécanisme par lequel JavaScript déplace conceptuellement les déclarations de variables et de fonctions en haut de leur portée avant l'exécution.

```javascript
// ══════════════════════════════════════════════════
// HOISTING DES FONCTIONS DÉCLARÉES
// ══════════════════════════════════════════════════

// ✅ Fonctionne : les déclarations de fonctions sont entièrement hoistées
direBonjour(); // "Bonjour !" — fonctionne avant la déclaration !

function direBonjour() {
    console.log("Bonjour !");
}

// Ce que JavaScript "voit" réellement (après hoisting) :
// function direBonjour() { console.log("Bonjour !"); } ← remontée en haut
// direBonjour(); ← exécuté après

// ══════════════════════════════════════════════════
// HOISTING DES VARIABLES var
// ══════════════════════════════════════════════════

console.log(x); // undefined (pas d'erreur !)
var x = 5;
console.log(x); // 5

// JavaScript voit :
// var x;           ← déclaration remontée (hoistée), valeur = undefined
// console.log(x);  ← undefined
// x = 5;           ← affectation reste en place
// console.log(x);  ← 5

// ══════════════════════════════════════════════════
// let et const : Temporal Dead Zone (TDZ)
// ══════════════════════════════════════════════════

// console.log(y); // ❌ ReferenceError: Cannot access 'y' before initialization
let y = 10;
// let et const sont techniquement hoistées mais pas initialisées.
// La période entre le début du scope et la déclaration s'appelle TDZ.
// Accéder à une variable dans la TDZ lève une ReferenceError.

// ══════════════════════════════════════════════════
// HOISTING DES EXPRESSIONS DE FONCTIONS
// ══════════════════════════════════════════════════

// direAuRevoir(); // ❌ TypeError: direAuRevoir is not a function
// (var direAuRevoir est hoistée mais vaut undefined, pas encore une fonction)

var direAuRevoir = function() {
    console.log("Au revoir !");
};

direAuRevoir(); // ✅ Fonctionne maintenant

// Résumé pratique :
// ✅ Utiliser les déclarations de fonctions pour les fonctions importantes
// ✅ Utiliser const et let — jamais var
// ✅ Déclarer les variables en haut du scope pour plus de clarté
```

---

## 3. Scope (Portée)

```javascript
// ══════════════════════════════════════════════════
// Les 4 types de scope en JavaScript
// ══════════════════════════════════════════════════

// 1. Global scope — accessible partout
const variableGlobale = "Je suis globale";

// 2. Function scope — accessible dans la fonction
function maFonction() {
    const variableLocale = "Je suis locale à maFonction";
    console.log(variableGlobale); // ✅ Accessible
    console.log(variableLocale);  // ✅ Accessible
}
// console.log(variableLocale); // ❌ ReferenceError

// 3. Block scope (let/const) — accessible dans le bloc {}
{
    let variableBloc = "Je suis dans un bloc";
    const constBloc = "Moi aussi";
    console.log(variableBloc); // ✅
}
// console.log(variableBloc); // ❌ ReferenceError

// 4. Module scope — accessible dans le module (avec import/export)
// (voir section 12)

// ══════════════════════════════════════════════════
// Scope chain (chaîne de portée)
// ══════════════════════════════════════════════════

const niveau0 = "niveau global";

function externe() {
    const niveau1 = "niveau externe";

    function milieu() {
        const niveau2 = "niveau milieu";

        function interne() {
            const niveau3 = "niveau interne";

            // Accès à toute la chaîne (de l'intérieur vers l'extérieur)
            console.log(niveau3); // ✅ Portée locale
            console.log(niveau2); // ✅ Portée parente
            console.log(niveau1); // ✅ Portée grand-parente
            console.log(niveau0); // ✅ Portée globale
        }

        interne();
        // console.log(niveau3); // ❌ — niveau3 n'existe pas ici
    }

    milieu();
}

externe();

// ══════════════════════════════════════════════════
// IIFE — Immediately Invoked Function Expression
// ══════════════════════════════════════════════════
// Créer un scope isolé pour éviter la pollution globale

(function() {
    const variablePrivee = "Je ne pollue pas le scope global !";
    console.log(variablePrivee); // ✅
})();

// console.log(variablePrivee); // ❌ ReferenceError

// IIFE avec arrow function
(() => {
    const autreVar = "IIFE avec arrow function";
    console.log(autreVar);
})();

// IIFE avec paramètres et valeur de retour
const resultatIIFE = (function(a, b) {
    return a + b;
})(10, 20);

console.log(resultatIIFE); // 30
```

---

## 4. Le mot-clé `this`

### `this` est l'une des notions les plus déroutantes de JavaScript

```javascript
// 'this' pointe vers l'OBJET COURANT — mais ça dépend du contexte !

// ══════════════════════════════════════════════════
// 1. this dans le contexte global
// ══════════════════════════════════════════════════
console.log(this); // En navigateur : window | En Node.js : module.exports

// ══════════════════════════════════════════════════
// 2. this dans une méthode d'objet
// ══════════════════════════════════════════════════
const personne = {
    prenom: "Alice",
    nom: "Dupont",
    nomComplet() {
        return `${this.prenom} ${this.nom}`; // this = personne
    },
    saluer() {
        console.log(`Bonjour, je suis ${this.nomComplet()}`);
    }
};

personne.saluer(); // "Bonjour, je suis Alice Dupont"

// ⚠️ ATTENTION : this change si la méthode est détachée !
const saluerDetache = personne.saluer;
// saluerDetache(); // ❌ Erreur ou résultat inattendu
// this n'est plus 'personne' — il pointe ailleurs !

// ══════════════════════════════════════════════════
// 3. this dans une fonction classique
// ══════════════════════════════════════════════════
function afficherThis() {
    console.log(this); // En mode strict : undefined | Sinon : window/global
}
afficherThis();

// Avec 'use strict'
function afficherThisStrict() {
    "use strict";
    console.log(this); // undefined
}

// ══════════════════════════════════════════════════
// 4. this dans les arrow functions
// ══════════════════════════════════════════════════
const objet = {
    valeur: 42,

    // Méthode classique — this = objet
    getValeurClassique: function() {
        return this.valeur; // ✅ 42
    },

    // Arrow function — this héritée du scope englobant (pas objet !)
    getValeurFleche: () => {
        return this.valeur; // ❌ undefined (this = contexte global)
    },

    // Pattern correct : méthode classique + arrow function imbriquée
    afficherApres: function() {
        setTimeout(() => {
            // Arrow function hérite 'this' de afficherApres → objet
            console.log(this.valeur); // ✅ 42
        }, 100);
    },

    // ❌ Problème sans arrow function
    afficherApresProbleme: function() {
        setTimeout(function() {
            console.log(this.valeur); // ❌ undefined (this perdu)
        }, 100);
    }
};

console.log(objet.getValeurClassique()); // 42
console.log(objet.getValeurFleche());    // undefined

// ══════════════════════════════════════════════════
// 5. Lier this explicitement : call, apply, bind
// ══════════════════════════════════════════════════
function presenterPersonne(ville, pays) {
    return `${this.prenom} ${this.nom}, de ${ville}, ${pays}`;
}

const alice = { prenom: "Alice", nom: "Dupont" };
const bob = { prenom: "Bob", nom: "Martin" };

// call() : appeler avec this explicite, arguments séparés
console.log(presenterPersonne.call(alice, "Paris", "France"));
// "Alice Dupont, de Paris, France"

console.log(presenterPersonne.call(bob, "Lyon", "France"));
// "Bob Martin, de Lyon, France"

// apply() : appeler avec this explicite, arguments en tableau
console.log(presenterPersonne.apply(alice, ["Paris", "France"]));
// "Alice Dupont, de Paris, France"

// bind() : créer une nouvelle fonction avec this lié définitivement
const presenterAlice = presenterPersonne.bind(alice);
console.log(presenterAlice("Nice", "France")); // "Alice Dupont, de Nice, France"
console.log(presenterAlice("Monaco", "Monaco")); // "Alice Dupont, de Monaco, Monaco"

// bind avec arguments partiels (currification)
const presenterAliceEnFrance = presenterPersonne.bind(alice, "Paris");
console.log(presenterAliceEnFrance("France")); // "Alice Dupont, de Paris, France"

// ══════════════════════════════════════════════════
// 6. this dans les classes
// ══════════════════════════════════════════════════
class Minuteur {
    constructor(nom) {
        this.nom = nom;
        this.secondes = 0;
    }

    // Méthode liée via arrow function dans le constructeur
    // → toujours le bon 'this' même si détachée
    demarrer() {
        this.intervalle = setInterval(() => {
            this.secondes++;
            console.log(`${this.nom}: ${this.secondes}s`);
            if (this.secondes >= 3) this.arreter();
        }, 1000);
    }

    arreter() {
        clearInterval(this.intervalle);
        console.log(`${this.nom} arrêté.`);
    }
}

const timer = new Minuteur("Timer A");
// timer.demarrer(); // Décommentez pour voir
```

---

## 5. Destructuring avancé

```javascript
// Valeurs par défaut + renommage
const config = { host: "localhost", port: undefined, ssl: true };
const { host, port = 3000, ssl, timeout = 30 } = config;
console.log(host, port, ssl, timeout); // "localhost" 3000 true 30

// Destructuring imbriqué profond
const reponseAPI = {
    statut: 200,
    donnees: {
        utilisateur: {
            id: 42,
            profil: {
                nom: "Alice",
                avatar: { url: "https://...", alt: "Photo d'Alice" }
            }
        },
        meta: { page: 1, total: 100 }
    }
};

const {
    statut,
    donnees: {
        utilisateur: { id, profil: { nom, avatar: { url: avatarUrl } } },
        meta: { page, total }
    }
} = reponseAPI;

console.log(statut, id, nom, avatarUrl, page, total);

// Destructuring dans les paramètres de fonction avec defaults
function creerBouton({
    texte = "Cliquer",
    couleur = "bleu",
    taille = "moyen",
    desactive = false,
    onClick = () => console.log("Clic !")
} = {}) {
    // Le = {} final permet d'appeler la fonction sans argument
    console.log(`Bouton: "${texte}" | ${couleur} | ${taille} | ${desactive ? "désactivé" : "actif"}`);
    if (!desactive) onClick();
}

creerBouton({ texte: "Envoyer", couleur: "vert" });
creerBouton(); // Tout par défaut !

// Destructuring de tableaux avec skip et rest
const [premier, , troisieme, ...reste] = [1, 2, 3, 4, 5, 6];
console.log(premier, troisieme, reste); // 1, 3, [4, 5, 6]

// Swap de variables élégant
let a = "premier", b = "deuxième";
[a, b] = [b, a];
console.log(a, b); // "deuxième" "premier"

// Destructuring depuis une fonction
function obtenirCoordonnees() {
    return { lat: 48.8566, lon: 2.3522, alt: 35 };
}
const { lat, lon } = obtenirCoordonnees();
console.log(lat, lon); // 48.8566 2.3522
```

---

## 6. Spread et Rest Operators

```javascript
// ══════════════════════════════════════════════════
// SPREAD OPERATOR (...) — "Étaler" les éléments
// ══════════════════════════════════════════════════

// Tableaux
const tab1 = [1, 2, 3];
const tab2 = [4, 5, 6];
const fusion = [...tab1, ...tab2];
console.log(fusion); // [1, 2, 3, 4, 5, 6]

// Insérer au milieu
const avecMilieu = [...tab1, 99, 100, ...tab2];
console.log(avecMilieu); // [1, 2, 3, 99, 100, 4, 5, 6]

// Copie de tableau (shallow)
const original = [1, 2, 3];
const copie = [...original];
copie.push(4);
console.log(original); // [1, 2, 3] — inchangé !
console.log(copie);    // [1, 2, 3, 4]

// Convertir itérables en tableau
const chaine = "JavaScript";
const lettres = [...chaine];
console.log(lettres); // ["J", "a", "v", "a", "S", "c", "r", "i", "p", "t"]

const set = new Set([1, 2, 2, 3, 3, 3]);
const tableauUnique = [...set];
console.log(tableauUnique); // [1, 2, 3]

// Objets
const base = { a: 1, b: 2, c: 3 };
const extension = { d: 4, e: 5 };
const fusionObjet = { ...base, ...extension };
console.log(fusionObjet); // { a: 1, b: 2, c: 3, d: 4, e: 5 }

// Les propriétés à droite écrasent celles à gauche
const parametresDefaut = { couleur: "rouge", taille: "M", prix: 29.99 };
const parametresUtilisateur = { taille: "XL", couleur: "bleu" };
const parametresFinaux = { ...parametresDefaut, ...parametresUtilisateur };
console.log(parametresFinaux); // { couleur: "bleu", taille: "XL", prix: 29.99 }

// Spread dans les appels de fonction
function somme3(a, b, c) { return a + b + c; }
const nombres = [10, 20, 30];
console.log(somme3(...nombres)); // 60 (équivalent à somme3(10, 20, 30))

// Math.max avec un tableau
const valeurs = [3, 7, 1, 9, 4, 6];
console.log(Math.max(...valeurs)); // 9
console.log(Math.min(...valeurs)); // 1

// ══════════════════════════════════════════════════
// REST OPERATOR (...) — "Rassembler" les éléments
// ══════════════════════════════════════════════════

// Dans les paramètres de fonction
function somme(...nombres) { // Collecte tous les arguments dans un tableau
    return nombres.reduce((total, n) => total + n, 0);
}
console.log(somme(1, 2, 3));        // 6
console.log(somme(1, 2, 3, 4, 5)); // 15
console.log(somme());               // 0

// Mélanger paramètres normaux et rest
function logAvecNiveau(niveau, ...messages) {
    const texte = messages.join(" ");
    console.log(`[${niveau.toUpperCase()}] ${texte}`);
}
logAvecNiveau("info", "Application", "démarrée", "avec", "succès");
// [INFO] Application démarrée avec succès

// Dans le destructuring
const [tete, ...queue] = [1, 2, 3, 4, 5];
console.log(tete, queue); // 1, [2, 3, 4, 5]

const { nom, ...autresProprietes } = { nom: "Alice", age: 28, ville: "Paris" };
console.log(nom, autresProprietes); // "Alice", { age: 28, ville: "Paris" }
```

---

## 7. Iterators et Generators

```javascript
// ══════════════════════════════════════════════════
// ITERATORS
// ══════════════════════════════════════════════════

// Un iterator est un objet avec une méthode next() qui retourne { value, done }
function creerIterateur(tableau) {
    let index = 0;

    return {
        next() {
            if (index < tableau.length) {
                return { value: tableau[index++], done: false };
            }
            return { value: undefined, done: true };
        }
    };
}

const iter = creerIterateur(["a", "b", "c"]);
console.log(iter.next()); // { value: "a", done: false }
console.log(iter.next()); // { value: "b", done: false }
console.log(iter.next()); // { value: "c", done: false }
console.log(iter.next()); // { value: undefined, done: true }

// Rendre un objet itérable (compatible avec for...of)
const plageNombres = {
    de: 1,
    a: 5,

    [Symbol.iterator]() { // Méthode spéciale qui retourne un iterator
        let courant = this.de;
        const fin = this.a;

        return {
            next() {
                if (courant <= fin) {
                    return { value: courant++, done: false };
                }
                return { value: undefined, done: true };
            }
        };
    }
};

for (const n of plageNombres) {
    console.log(n); // 1, 2, 3, 4, 5
}

console.log([...plageNombres]); // [1, 2, 3, 4, 5]

// ══════════════════════════════════════════════════
// GENERATORS
// ══════════════════════════════════════════════════
// Les generators sont des fonctions qui peuvent être "pausées" et "reprises"

function* generateur() {
    console.log("Début");
    yield 1; // Pause ici, retourne 1
    console.log("Après 1");
    yield 2; // Pause ici, retourne 2
    console.log("Après 2");
    yield 3; // Pause ici, retourne 3
    console.log("Fin");
}

const gen = generateur();
console.log(gen.next()); // "Début", { value: 1, done: false }
console.log(gen.next()); // "Après 1", { value: 2, done: false }
console.log(gen.next()); // "Après 2", { value: 3, done: false }
console.log(gen.next()); // "Fin", { value: undefined, done: true }

// Generator infini — suite de Fibonacci
function* fibonacci() {
    let [a, b] = [0, 1];
    while (true) { // Boucle infinie — OK car on yield à chaque itération
        yield a;
        [a, b] = [b, a + b];
    }
}

const fib = fibonacci();
const premiers10 = Array.from({ length: 10 }, () => fib.next().value);
console.log(premiers10); // [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]

// Generator avec plage de nombres
function* plage(debut, fin, pas = 1) {
    for (let i = debut; i <= fin; i += pas) {
        yield i;
    }
}

console.log([...plage(1, 10)]);     // [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
console.log([...plage(0, 100, 10)]); // [0, 10, 20, ..., 100]

// Generators asynchrones (async generators)
async function* genererDonnees() {
    for (let i = 1; i <= 3; i++) {
        await new Promise(r => setTimeout(r, 300)); // Simuler API
        yield { id: i, donnee: `Donnée ${i}` };
    }
}

async function consommerGenerator() {
    for await (const item of genererDonnees()) {
        console.log("Reçu :", item);
    }
}

consommerGenerator();
```

---

## 8. Proxy et Reflect

```javascript
// PROXY — Intercepter les opérations sur un objet
const cible = { nom: "Alice", age: 28 };

const proxy = new Proxy(cible, {
    // get : intercepter la lecture d'une propriété
    get(objet, propriete) {
        console.log(`📖 Lecture de "${propriete}"`);
        return Reflect.get(objet, propriete);
    },

    // set : intercepter l'écriture d'une propriété
    set(objet, propriete, valeur) {
        if (propriete === "age" && typeof valeur !== "number") {
            throw new TypeError("L'âge doit être un nombre !");
        }
        if (propriete === "age" && (valeur < 0 || valeur > 150)) {
            throw new RangeError("L'âge doit être entre 0 et 150 !");
        }
        console.log(`✏️ Écriture de "${propriete}" = ${valeur}`);
        return Reflect.set(objet, propriete, valeur);
    },

    // deleteProperty : intercepter la suppression
    deleteProperty(objet, propriete) {
        console.log(`🗑️ Suppression de "${propriete}"`);
        return Reflect.deleteProperty(objet, propriete);
    },

    // has : intercepter l'opérateur 'in'
    has(objet, propriete) {
        console.log(`🔍 Vérification de "${propriete}"`);
        return Reflect.has(objet, propriete);
    }
});

proxy.nom;              // 📖 Lecture de "nom"
proxy.age = 30;         // ✏️ Écriture de "age" = 30
// proxy.age = "trente"; // ❌ TypeError !
// proxy.age = -5;       // ❌ RangeError !
"nom" in proxy;         // 🔍 Vérification de "nom"
delete proxy.age;       // 🗑️ Suppression de "age"

// Proxy pour validation automatique
function creerObjetValide(schema) {
    return new Proxy({}, {
        set(objet, propriete, valeur) {
            const regle = schema[propriete];
            if (!regle) throw new Error(`Propriété "${propriete}" non autorisée`);

            const typeAttendu = regle.type;
            if (typeof valeur !== typeAttendu && valeur !== null) {
                throw new TypeError(
                    `"${propriete}" doit être de type ${typeAttendu}, reçu ${typeof valeur}`
                );
            }

            if (regle.min !== undefined && valeur < regle.min) {
                throw new RangeError(`"${propriete}" doit être ≥ ${regle.min}`);
            }
            if (regle.max !== undefined && valeur > regle.max) {
                throw new RangeError(`"${propriete}" doit être ≤ ${regle.max}`);
            }
            if (regle.pattern && !regle.pattern.test(valeur)) {
                throw new Error(`"${propriete}" ne correspond pas au format requis`);
            }

            return Reflect.set(objet, propriete, valeur);
        }
    });
}

const utilisateur = creerObjetValide({
    nom: { type: "string" },
    age: { type: "number", min: 0, max: 150 },
    email: { type: "string", pattern: /^[^\s@]+@[^\s@]+\.[^\s@]+$/ }
});

utilisateur.nom = "Alice"; // ✅
utilisateur.age = 28;      // ✅
utilisateur.email = "alice@example.com"; // ✅

try {
    utilisateur.age = -5; // ❌ RangeError
} catch (e) { console.error(e.message); }

try {
    utilisateur.email = "pas-un-email"; // ❌ Error format
} catch (e) { console.error(e.message); }
```

---

## 9. Exercices pratiques

### Exercice 1 — Bibliothèque de fonctions utilitaires

```javascript
// Créer une bibliothèque utilitaire avec closures et currying

const _ = (() => { // IIFE pour encapsuler
    // Fonctions de base
    const compose = (...fns) => x => fns.reduceRight((acc, fn) => fn(acc), x);
    const pipe = (...fns) => x => fns.reduce((acc, fn) => fn(acc), x);
    const curry = fn => function curried(...args) {
        return args.length >= fn.length
            ? fn(...args)
            : (...more) => curried(...args, ...more);
    };

    // Utilitaires pour tableaux
    const groupBy = curry((fn, tableau) =>
        tableau.reduce((groupes, item) => {
            const cle = fn(item);
            return { ...groupes, [cle]: [...(groupes[cle] || []), item] };
        }, {})
    );

    const sortBy = curry((fn, tableau) =>
        [...tableau].sort((a, b) => {
            const va = fn(a), vb = fn(b);
            return va < vb ? -1 : va > vb ? 1 : 0;
        })
    );

    const unique = (tableau, fn = x => x) => {
        const vu = new Set();
        return tableau.filter(item => {
            const cle = fn(item);
            if (vu.has(cle)) return false;
            vu.add(cle);
            return true;
        });
    };

    return { compose, pipe, curry, groupBy, sortBy, unique };
})();

// Tests
const produits = [
    { nom: "A", categorie: "tech", prix: 100 },
    { nom: "B", categorie: "sport", prix: 50 },
    { nom: "C", categorie: "tech", prix: 200 },
    { nom: "D", categorie: "sport", prix: 75 },
    { nom: "A", categorie: "tech", prix: 100 }, // Doublon
];

const groupesParCat = _.groupBy(p => p.categorie, produits);
console.log(Object.keys(groupesParCat)); // ["tech", "sport"]

const triésParPrix = _.sortBy(p => p.prix, produits);
console.log(triésParPrix.map(p => p.prix)); // [50, 75, 100, 100, 200]

const sansDoublons = _.unique(produits, p => p.nom);
console.log(sansDoublons.length); // 4 (A en double supprimé)

const transformer = _.pipe(
    arr => arr.filter(p => p.categorie === "tech"),
    arr => _.sortBy(p => p.prix)(arr),
    arr => arr.map(p => `${p.nom}: ${p.prix}€`)
);
console.log(transformer(produits)); // ["A: 100€", "C: 200€"]
```

---

## 📚 Ressources

- [MDN — Closures](https://developer.mozilla.org/fr/docs/Web/JavaScript/Closures)
- [MDN — this](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Operators/this)
- [MDN — Generators](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Generator)
- [MDN — Proxy](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
- [JavaScript.info — Closures](https://fr.javascript.info/closure)
- [JavaScript.info — Generators](https://fr.javascript.info/generators)

---

**Suite du cours :** [14 — Performance et Optimisation →](../14-performance/README.md)
