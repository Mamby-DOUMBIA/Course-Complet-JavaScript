# 04 — Structures de Contrôle

> **Niveau :** Débutant  
> **Durée estimée :** 3 heures  
> **Prérequis :** Section 03

---

## Table des matières

1. [if / else — La prise de décision](#1-if--else--la-prise-de-décision)
2. [switch — Les cas multiples](#2-switch--les-cas-multiples)
3. [Boucles — Répéter des actions](#3-boucles--répéter-des-actions)
4. [break et continue](#4-break-et-continue)
5. [Exercices pratiques](#5-exercices-pratiques)

---

## 1. if / else — La prise de décision

### Explication simple

Une structure `if/else` est comme un carrefour dans la vie réelle :

```
      ┌─────────────────────┐
      │   Est-ce qu'il       │
      │     pleut ?          │
      └──────────┬──────────┘
                 │
        ┌────────┴────────┐
        │ OUI (true)      │ NON (false)
        │                 │
        ▼                 ▼
  ┌──────────┐      ┌──────────┐
  │  Prendre │      │   Ne pas │
  │  un      │      │   prendre│
  │  parapluie│     │de parapluie│
  └──────────┘      └──────────┘
```

### Syntaxe de base

```javascript
// Structure if seul
if (condition) {
    // Ce code s'exécute seulement si la condition est vraie (true)
}

// Structure if / else
if (condition) {
    // Ce code s'exécute si la condition est vraie
} else {
    // Ce code s'exécute si la condition est fausse
}

// Structure if / else if / else
if (condition1) {
    // Code si condition1 est vraie
} else if (condition2) {
    // Code si condition2 est vraie (et condition1 est fausse)
} else if (condition3) {
    // Code si condition3 est vraie (et les autres sont fausses)
} else {
    // Code si TOUTES les conditions sont fausses
}
```

### Exemples simples

```javascript
// Exemple 1 : Vérification de l'âge
const age = 20;

if (age >= 18) {
    console.log("Vous êtes majeur.");
} else {
    console.log("Vous êtes mineur.");
}
// Résultat : "Vous êtes majeur."

// Exemple 2 : Note scolaire
const note = 14;

if (note >= 16) {
    console.log("Très bien — Félicitations !");
} else if (note >= 14) {
    console.log("Bien");
} else if (note >= 12) {
    console.log("Assez bien");
} else if (note >= 10) {
    console.log("Passable");
} else {
    console.log("Insuffisant — Continuez vos efforts !");
}
// Résultat : "Bien"

// Exemple 3 : Heure de la journée
const heure = new Date().getHours(); // Heure actuelle (0-23)

if (heure >= 5 && heure < 12) {
    console.log("Bonjour !");
} else if (heure >= 12 && heure < 18) {
    console.log("Bon après-midi !");
} else if (heure >= 18 && heure < 22) {
    console.log("Bonne soirée !");
} else {
    console.log("Bonne nuit !");
}
```

### Exemples avancés

```javascript
// Exemple avancé 1 : Système de permissions
const utilisateur = {
    nom: "Alice",
    role: "moderateur",
    estBanni: false,
    abonnementPremium: true
};

function verifierAcces(utilisateur, ressource) {
    // Vérification 1 : l'utilisateur est-il banni ?
    if (utilisateur.estBanni) {
        return `❌ Accès refusé : ${utilisateur.nom} est banni.`;
    }
    
    // Vérification 2 : type de ressource
    if (ressource === "admin") {
        // Seuls les admins peuvent accéder
        if (utilisateur.role === "admin") {
            return `✅ Accès administrateur accordé à ${utilisateur.nom}.`;
        } else {
            return `❌ Accès refusé : droits insuffisants.`;
        }
    } else if (ressource === "premium") {
        // Les admins et les abonnés premium peuvent accéder
        if (utilisateur.role === "admin" || utilisateur.abonnementPremium) {
            return `✅ Accès premium accordé à ${utilisateur.nom}.`;
        } else {
            return `❌ Accès refusé : abonnement premium requis.`;
        }
    } else {
        // Ressource publique — tout le monde peut accéder
        return `✅ Accès accordé à ${utilisateur.nom}.`;
    }
}

console.log(verifierAcces(utilisateur, "admin"));   // ❌ droits insuffisants
console.log(verifierAcces(utilisateur, "premium")); // ✅ accès premium (abonnement)
console.log(verifierAcces(utilisateur, "public"));  // ✅ accès accordé

// Exemple avancé 2 : Calculatrice avec validation
function calculer(a, b, operation) {
    // Validation des entrées
    if (typeof a !== "number" || isNaN(a)) {
        return { succes: false, erreur: "Le premier nombre est invalide." };
    }
    if (typeof b !== "number" || isNaN(b)) {
        return { succes: false, erreur: "Le deuxième nombre est invalide." };
    }
    
    let resultat;
    
    if (operation === "addition") {
        resultat = a + b;
    } else if (operation === "soustraction") {
        resultat = a - b;
    } else if (operation === "multiplication") {
        resultat = a * b;
    } else if (operation === "division") {
        if (b === 0) {
            return { succes: false, erreur: "Division par zéro impossible." };
        }
        resultat = a / b;
    } else {
        return { succes: false, erreur: `Opération inconnue : "${operation}".` };
    }
    
    return { succes: true, resultat: resultat };
}

console.log(calculer(10, 5, "addition"));       // { succes: true, resultat: 15 }
console.log(calculer(10, 0, "division"));       // { succes: false, erreur: "Division par zéro..." }
console.log(calculer(10, 5, "modulo"));         // { succes: false, erreur: "Opération inconnue..." }
```

### Erreurs fréquentes des débutants

```javascript
// ❌ Erreur 1 : utiliser = au lieu de === dans une condition
let x = 5;
// if (x = 10) { ... }  // FAUX ! Ceci affecte 10 à x, ne compare pas
if (x === 10) { ... }   // CORRECT

// ❌ Erreur 2 : oublier les accolades pour plusieurs instructions
if (true)
    console.log("Ligne 1"); // ✅ S'exécute
    console.log("Ligne 2"); // ❌ Toujours exécutée, pas dans le if !

// ✅ Correct
if (true) {
    console.log("Ligne 1");
    console.log("Ligne 2");
}

// ❌ Erreur 3 : conditions contradictoires
let note2 = 15;
if (note2 >= 14) {
    console.log("Bien");
} else if (note2 >= 16) {  // ❌ Cette condition ne sera JAMAIS vraie
    console.log("Très bien"); // Car si note >= 16, elle est aussi >= 14
}
// ✅ Correct : toujours mettre les conditions les plus restrictives en premier
if (note2 >= 16) {
    console.log("Très bien");
} else if (note2 >= 14) {
    console.log("Bien");
}
```

---

## 2. switch — Les cas multiples

### Explication simple

`switch` est utile quand vous avez **une seule variable à comparer avec plusieurs valeurs possibles**. C'est plus lisible que de nombreux `else if` pour tester une seule variable.

### Syntaxe

```javascript
switch (expression) {
    case valeur1:
        // Code si expression === valeur1
        break; // IMPORTANT : stoppe l'exécution du switch
    case valeur2:
        // Code si expression === valeur2
        break;
    case valeur3:
    case valeur4:
        // Code si expression === valeur3 OU valeur4 (groupement de cas)
        break;
    default:
        // Code si aucun case ne correspond (comme le else final)
}
```

### Exemples détaillés

```javascript
// Exemple 1 : Jour de la semaine
const jourNumero = 3; // 0 = Dimanche, 1 = Lundi, ...

switch (jourNumero) {
    case 0:
        console.log("Dimanche");
        break;
    case 1:
        console.log("Lundi");
        break;
    case 2:
        console.log("Mardi");
        break;
    case 3:
        console.log("Mercredi");
        break;
    case 4:
        console.log("Jeudi");
        break;
    case 5:
        console.log("Vendredi");
        break;
    case 6:
        console.log("Samedi");
        break;
    default:
        console.log("Numéro de jour invalide");
}
// Résultat : "Mercredi"

// Exemple 2 : Groupement de cas (jours ouvrés vs week-end)
const jour = new Date().getDay(); // 0-6

switch (jour) {
    case 0:
    case 6:
        // Les deux cas tombent ici (pas de break entre eux)
        console.log("C'est le week-end ! 🎉");
        break;
    case 1:
    case 2:
    case 3:
    case 4:
    case 5:
        console.log("C'est un jour ouvré. 💼");
        break;
}

// Exemple 3 : Commandes d'une application
function executerCommande(commande, valeur) {
    switch (commande) {
        case "aide":
            console.log("Commandes disponibles : aide, version, quitter, bonjour");
            break;
        case "version":
            console.log("Application v1.0.0");
            break;
        case "bonjour":
            const prenom = valeur || "utilisateur";
            console.log(`Bonjour, ${prenom} !`);
            break;
        case "quitter":
            console.log("Au revoir !");
            // process.exit(0); // En Node.js
            break;
        default:
            console.log(`❌ Commande inconnue : "${commande}". Tapez "aide" pour voir les commandes.`);
    }
}

executerCommande("bonjour", "Alice"); // Bonjour, Alice !
executerCommande("version");          // Application v1.0.0
executerCommande("xyz");              // ❌ Commande inconnue

// Exemple 4 : switch avec return (dans une fonction)
function obtenirSymboleMonnaie(code) {
    switch (code.toUpperCase()) {
        case "EUR": return "€";
        case "USD": return "$";
        case "GBP": return "£";
        case "JPY": return "¥";
        case "CHF": return "Fr";
        default:    return code; // Retourner le code tel quel si inconnu
    }
}

console.log(obtenirSymboleMonnaie("EUR")); // €
console.log(obtenirSymboleMonnaie("usd")); // $
console.log(obtenirSymboleMonnaie("BTC")); // BTC
```

### switch vs if/else : quand utiliser quoi ?

```javascript
// Utiliser switch quand : une seule variable, plusieurs valeurs exactes
switch (statut) {
    case "actif": // ...
    case "inactif": // ...
    case "suspendu": // ...
}

// Utiliser if/else quand : conditions complexes, plages de valeurs, plusieurs variables
if (age >= 18 && aUneCarteID) { // ...
} else if (score > 75 || estVIP) { // ...
}
```

---

## 3. Boucles — Répéter des actions

### Explication simple

Une **boucle** permet d'exécuter du code plusieurs fois sans avoir à le réécrire. C'est comme dire "fais ça 10 fois" au lieu de l'écrire 10 fois.

### La boucle `for`

La boucle `for` est idéale quand vous **savez combien de fois** vous voulez répéter.

```javascript
// Syntaxe
for (initialisation; condition; incrément) {
    // Code répété
}

// Décomposition
for (
    let i = 0;    // 1. Initialisation : exécutée UNE SEULE FOIS au début
    i < 5;        // 2. Condition : vérifiée AVANT chaque itération
    i++           // 3. Incrément : exécuté APRÈS chaque itération
) {
    console.log(`Itération ${i}`);
}

// Exemple simple : compter de 1 à 10
for (let i = 1; i <= 10; i++) {
    console.log(i);
}
// Affiche : 1, 2, 3, 4, 5, 6, 7, 8, 9, 10

// Compter à rebours
for (let i = 10; i >= 1; i--) {
    console.log(i);
}
// Affiche : 10, 9, 8, ..., 1

// Boucle avec un pas différent (aller de 2 en 2)
for (let i = 0; i <= 20; i += 2) {
    console.log(i);
}
// Affiche : 0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20

// Boucle sur un tableau
const fruits = ["pomme", "banane", "orange", "kiwi", "fraise"];

for (let i = 0; i < fruits.length; i++) {
    console.log(`Fruit ${i + 1} : ${fruits[i]}`);
}
// Fruit 1 : pomme
// Fruit 2 : banane
// ...

// Calculer la somme d'un tableau
const nombres = [5, 12, 8, 3, 17, 9, 24];
let somme = 0;

for (let i = 0; i < nombres.length; i++) {
    somme += nombres[i];
}
console.log(`Somme : ${somme}`); // Somme : 78

// Table de multiplication
const nombre = 7;
console.log(`\nTable de ${nombre} :`);
for (let i = 1; i <= 10; i++) {
    console.log(`${nombre} × ${i} = ${nombre * i}`);
}
```

### La boucle `for...of` (ES6) — Pour les tableaux

```javascript
// for...of : parcourir les éléments d'un tableau (syntaxe plus lisible)
const fruits = ["pomme", "banane", "orange", "kiwi"];

for (const fruit of fruits) {
    console.log(fruit);
}
// pomme, banane, orange, kiwi

// Avec index : utiliser entries()
for (const [index, fruit] of fruits.entries()) {
    console.log(`${index + 1}. ${fruit}`);
}
// 1. pomme
// 2. banane
// ...

// Parcourir une chaîne
for (const lettre of "Bonjour") {
    console.log(lettre);
}
// B, o, n, j, o, u, r

// Calcul avec for...of
const prix = [12.50, 5.99, 34.00, 8.75, 22.10];
let total = 0;

for (const p of prix) {
    total += p;
}
console.log(`Total : ${total.toFixed(2)}€`); // Total : 83.34€
```

### La boucle `for...in` — Pour les objets

```javascript
// for...in : parcourir les propriétés d'un objet
const personne = {
    prenom: "Alice",
    nom: "Dupont",
    age: 28,
    ville: "Paris",
    metier: "Développeuse"
};

for (const cle in personne) {
    console.log(`${cle}: ${personne[cle]}`);
}
// prenom: Alice
// nom: Dupont
// age: 28
// ville: Paris
// metier: Développeuse

// ⚠️ Attention : for...in inclut les propriétés héritées
// Utilisez hasOwnProperty() pour être sûr
for (const cle in personne) {
    if (personne.hasOwnProperty(cle)) {
        console.log(`${cle}: ${personne[cle]}`);
    }
}

// Alternative moderne : Object.entries()
for (const [cle, valeur] of Object.entries(personne)) {
    console.log(`${cle}: ${valeur}`);
}
```

### La boucle `while` — Tant que la condition est vraie

```javascript
// Syntaxe
while (condition) {
    // Code répété TANT QUE la condition est vraie
    // ⚠️ Toujours modifier quelque chose pour éviter une boucle infinie !
}

// Exemple 1 : compter jusqu'à 5
let compteur = 1;

while (compteur <= 5) {
    console.log(`Compteur : ${compteur}`);
    compteur++; // IMPORTANT : sans ceci, boucle infinie !
}
// Compteur : 1, 2, 3, 4, 5

// Exemple 2 : chercher un élément
const nombres = [3, 7, 12, 5, 19, 8, 24, 1];
let index = 0;
let trouvé = false;
const cible = 19;

while (index < nombres.length && !trouvé) {
    if (nombres[index] === cible) {
        trouvé = true;
        console.log(`${cible} trouvé à l'index ${index} !`);
    }
    index++;
}

if (!trouvé) {
    console.log(`${cible} n'est pas dans le tableau.`);
}

// Exemple 3 : diviser un nombre jusqu'à ce qu'il soit <= 1
let valeur = 1024;
let etapes = 0;

while (valeur > 1) {
    valeur = valeur / 2;
    etapes++;
    console.log(`Étape ${etapes} : ${valeur}`);
}
// Étape 1 : 512
// Étape 2 : 256
// ...jusqu'à 1
console.log(`${etapes} étapes pour arriver à 1 (c'est log2(1024) !)`);

// Exemple 4 : while pour simuler une validation
// (dans un contexte Node.js, on utiliserait readline)
function simulerSaisie(tableauSaisies) {
    let indexSaisie = 0;
    let motDePasse = "";
    
    while (motDePasse !== "correct123") {
        motDePasse = tableauSaisies[indexSaisie++];
        
        if (motDePasse === "correct123") {
            console.log("✅ Mot de passe correct !");
        } else if (indexSaisie < tableauSaisies.length) {
            console.log("❌ Mot de passe incorrect. Réessayez.");
        } else {
            console.log("❌ Trop de tentatives. Compte bloqué.");
            break;
        }
    }
}

simulerSaisie(["abc", "123", "passw", "correct123"]);
```

### La boucle `do...while` — Au moins une fois

```javascript
// do...while s'exécute AU MOINS UNE FOIS, puis vérifie la condition
do {
    // Ce code s'exécute au moins une fois
} while (condition);

// Exemple 1 : menu interactif (simulé)
const menus = ["afficher", "afficher", "quitter"];
let indexMenu = 0;
let choix;

do {
    choix = menus[indexMenu++];
    console.log(`Choix : ${choix}`);
    
    if (choix === "afficher") {
        console.log("Affichage des données...");
    }
} while (choix !== "quitter" && indexMenu < menus.length);

console.log("Programme terminé.");

// Différence avec while :
// while : la condition est vérifiée AVANT (peut ne jamais s'exécuter)
// do...while : la condition est vérifiée APRÈS (s'exécute au moins une fois)

let nombreWhile = 100; // Condition fausse dès le départ
while (nombreWhile < 10) {
    console.log("while : ne s'affiche jamais");
}

let nombreDoWhile = 100; // Même condition fausse dès le départ
do {
    console.log("do...while : s'affiche UNE FOIS malgré la condition fausse");
} while (nombreDoWhile < 10);
```

---

## 4. break et continue

### `break` — Sortir d'une boucle

```javascript
// break interrompt complètement la boucle

// Exemple 1 : chercher un nombre premier
function estPremier(n) {
    if (n < 2) return false;
    
    for (let i = 2; i <= Math.sqrt(n); i++) {
        if (n % i === 0) {
            return false; // Divisible → pas premier → retourner false
        }
    }
    return true;
}

// Trouver le premier multiple de 7 après 50
for (let i = 51; i <= 1000; i++) {
    if (i % 7 === 0) {
        console.log(`Premier multiple de 7 après 50 : ${i}`);
        break; // On arrête dès qu'on l'a trouvé
    }
}
// Premier multiple de 7 après 50 : 56

// Exemple 2 : chercher dans un tableau
const utilisateurs = [
    { id: 1, nom: "Alice" },
    { id: 2, nom: "Bob" },
    { id: 3, nom: "Charlie" },
    { id: 4, nom: "Diana" }
];

const idRecherche = 3;
let utilisateurTrouve = null;

for (const utilisateur of utilisateurs) {
    if (utilisateur.id === idRecherche) {
        utilisateurTrouve = utilisateur;
        break; // Inutile de continuer après avoir trouvé
    }
}

console.log(utilisateurTrouve); // { id: 3, nom: "Charlie" }
```

### `continue` — Passer à l'itération suivante

```javascript
// continue saute l'itération courante et passe à la suivante

// Exemple 1 : afficher uniquement les nombres pairs
for (let i = 1; i <= 10; i++) {
    if (i % 2 !== 0) {
        continue; // Nombre impair → passer au suivant
    }
    console.log(i); // Seulement les pairs
}
// 2, 4, 6, 8, 10

// Exemple 2 : ignorer les valeurs invalides
const donnees = [5, null, 12, undefined, 8, NaN, 3, 0, 17];
const validesSomme = [];

for (const valeur of donnees) {
    // Ignorer les valeurs invalides
    if (valeur === null || valeur === undefined || isNaN(valeur)) {
        continue; // Passer aux invalides
    }
    validesSomme.push(valeur);
}

console.log("Valeurs valides :", validesSomme); // [5, 12, 8, 3, 0, 17]
console.log("Somme :", validesSomme.reduce((a, b) => a + b, 0)); // 45

// Exemple 3 : filtrer des utilisateurs
const employes = [
    { nom: "Alice", actif: true, salaire: 3500 },
    { nom: "Bob", actif: false, salaire: 2800 },
    { nom: "Charlie", actif: true, salaire: 4200 },
    { nom: "Diana", actif: false, salaire: 3100 },
    { nom: "Eve", actif: true, salaire: 3900 }
];

let totalSalairesActifs = 0;
let nbEmployesActifs = 0;

for (const employe of employes) {
    if (!employe.actif) {
        continue; // Ignorer les employés inactifs
    }
    
    totalSalairesActifs += employe.salaire;
    nbEmployesActifs++;
    console.log(`${employe.nom} : ${employe.salaire}€`);
}

console.log(`\nTotal : ${totalSalairesActifs}€`);
console.log(`Moyenne : ${(totalSalairesActifs / nbEmployesActifs).toFixed(0)}€`);
```

---

## 5. Exercices pratiques

### Exercice 1 — Table de multiplication

**Consigne :** Générez et affichez les 10 premières tables de multiplication.

```javascript
// Corrigé
console.log("=== Tables de multiplication ===\n");

for (let i = 1; i <= 10; i++) {
    console.log(`Table de ${i} :`);
    for (let j = 1; j <= 10; j++) {
        const resultat = String(i * j).padStart(3, " ");
        process.stdout.write(`${i}×${j}=${resultat}  `);
        if (j === 10) process.stdout.write("\n");
    }
    console.log("");
}
```

### Exercice 2 — FizzBuzz classique

**Consigne :** Pour les nombres de 1 à 100 :
- Si le nombre est divisible par 3 → afficher "Fizz"
- Si divisible par 5 → afficher "Buzz"
- Si divisible par 3 ET 5 → afficher "FizzBuzz"
- Sinon → afficher le nombre

```javascript
// Corrigé
for (let i = 1; i <= 100; i++) {
    if (i % 15 === 0) {      // 15 = 3 × 5, divisible par les deux
        console.log("FizzBuzz");
    } else if (i % 3 === 0) {
        console.log("Fizz");
    } else if (i % 5 === 0) {
        console.log("Buzz");
    } else {
        console.log(i);
    }
}
```

### Exercice 3 — Analyse de données

**Consigne :** Analysez un tableau de notes et calculez des statistiques.

```javascript
// Corrigé complet
const notes = [12, 15, 8, 17, 5, 14, 11, 18, 9, 16, 7, 13, 10, 19, 6];

let somme = 0;
let min = notes[0];
let max = notes[0];
const repartition = { insuffisant: 0, passable: 0, bien: 0, tresBien: 0 };

for (const note of notes) {
    somme += note;
    
    if (note < min) min = note;
    if (note > max) max = note;
    
    if (note < 10) repartition.insuffisant++;
    else if (note < 12) repartition.passable++;
    else if (note < 16) repartition.bien++;
    else repartition.tresBien++;
}

const moyenne = somme / notes.length;

console.log("=== Analyse des notes ===");
console.log(`Nombre de notes : ${notes.length}`);
console.log(`Moyenne : ${moyenne.toFixed(2)}/20`);
console.log(`Note minimale : ${min}/20`);
console.log(`Note maximale : ${max}/20`);
console.log(`\nRépartition :`);
console.log(`  Insuffisant (<10) : ${repartition.insuffisant} élève(s)`);
console.log(`  Passable (10-11)  : ${repartition.passable} élève(s)`);
console.log(`  Bien (12-15)      : ${repartition.bien} élève(s)`);
console.log(`  Très bien (≥16)   : ${repartition.tresBien} élève(s)`);
```

---

## 📚 Ressources

- [MDN — if...else](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Statements/if...else)
- [MDN — switch](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Statements/switch)
- [MDN — Boucles et itérations](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Loops_and_iteration)
- [JavaScript.info — Structures de contrôle](https://fr.javascript.info/ifelse)

---

**Suite du cours :** [05 — Fonctions →](../05-functions/README.md)
