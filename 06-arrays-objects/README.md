# 06 — Tableaux et Objets

> **Niveau :** Intermédiaire  
> **Durée estimée :** 5 heures  
> **Prérequis :** Section 05

---

## Table des matières

1. [Les Tableaux (Arrays)](#1-les-tableaux-arrays)
2. [Méthodes de tableaux](#2-méthodes-de-tableaux)
3. [Les Objets JavaScript](#3-les-objets-javascript)
4. [Manipulation avancée des objets](#4-manipulation-avancée-des-objets)
5. [Exercices pratiques](#5-exercices-pratiques)

---

## 1. Les Tableaux (Arrays)

### Création de tableaux

```javascript
// Méthode 1 : tableau littéral (recommandé)
const fruits = ["pomme", "banane", "orange"];
const nombres = [1, 2, 3, 4, 5];
const mixte = [42, "bonjour", true, null, { nom: "Alice" }]; // Peut mélanger les types

// Méthode 2 : constructeur Array
const tableau1 = new Array(3); // Tableau vide de longueur 3 : [undefined, undefined, undefined]
const tableau2 = new Array(1, 2, 3); // [1, 2, 3]

// Tableau vide
const vide = [];
console.log(vide.length); // 0

// Accéder aux éléments (index commence à 0)
const couleurs = ["rouge", "vert", "bleu", "jaune", "violet"];
console.log(couleurs[0]);  // "rouge" (premier élément)
console.log(couleurs[2]);  // "bleu"
console.log(couleurs[couleurs.length - 1]); // "violet" (dernier élément)
console.log(couleurs.at(-1)); // "violet" (ES2022 — index négatif)
console.log(couleurs.at(-2)); // "jaune"

// Modifier un élément
couleurs[1] = "vert foncé";
console.log(couleurs); // ["rouge", "vert foncé", "bleu", "jaune", "violet"]

// Tableaux multidimensionnels (tableaux de tableaux)
const matrice = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

console.log(matrice[0]);    // [1, 2, 3]
console.log(matrice[1][2]); // 6 (deuxième rangée, troisième colonne)
console.log(matrice[2][0]); // 7

// Parcourir une matrice
for (const rangee of matrice) {
    for (const element of rangee) {
        process.stdout.write(element + " ");
    }
    console.log();
}
// 1 2 3
// 4 5 6
// 7 8 9
```

---

## 2. Méthodes de tableaux

### Ajouter et supprimer des éléments

```javascript
const fruits = ["pomme", "banane"];

// push() : Ajouter à la fin
fruits.push("orange");
console.log(fruits); // ["pomme", "banane", "orange"]

fruits.push("kiwi", "fraise"); // Ajouter plusieurs
console.log(fruits); // ["pomme", "banane", "orange", "kiwi", "fraise"]

// pop() : Supprimer et retourner le dernier
const dernierFruit = fruits.pop();
console.log(dernierFruit); // "fraise"
console.log(fruits);       // ["pomme", "banane", "orange", "kiwi"]

// unshift() : Ajouter au début
fruits.unshift("mangue");
console.log(fruits); // ["mangue", "pomme", "banane", "orange", "kiwi"]

// shift() : Supprimer et retourner le premier
const premierFruit = fruits.shift();
console.log(premierFruit); // "mangue"
console.log(fruits);       // ["pomme", "banane", "orange", "kiwi"]

// splice() : Supprimer/ajouter à n'importe quelle position
const villes = ["Paris", "Lyon", "Marseille", "Bordeaux", "Lille"];

// Supprimer 1 élément à l'index 2
const supprimes = villes.splice(2, 1);
console.log(supprimes); // ["Marseille"]
console.log(villes);    // ["Paris", "Lyon", "Bordeaux", "Lille"]

// Insérer des éléments à l'index 1 (sans supprimer)
villes.splice(1, 0, "Nantes", "Strasbourg");
console.log(villes); // ["Paris", "Nantes", "Strasbourg", "Lyon", "Bordeaux", "Lille"]

// Remplacer : supprimer 2 et insérer de nouveaux
villes.splice(2, 2, "Toulouse");
console.log(villes); // ["Paris", "Nantes", "Toulouse", "Bordeaux", "Lille"]
```

### Recherche et test

```javascript
const nombres = [5, 12, 8, 3, 19, 7, 15];

// indexOf() : Trouver l'index d'un élément
console.log(nombres.indexOf(8));   // 2
console.log(nombres.indexOf(100)); // -1 (non trouvé)

// includes() : Vérifier si un élément existe
console.log(nombres.includes(19)); // true
console.log(nombres.includes(99)); // false

// find() : Trouver le premier élément correspondant
const premierGrand = nombres.find(n => n > 10);
console.log(premierGrand); // 12

// findIndex() : Trouver l'index du premier élément correspondant
const indexPremierGrand = nombres.findIndex(n => n > 10);
console.log(indexPremierGrand); // 1

// findLast() : Dernier élément correspondant (ES2023)
const dernierGrand = nombres.findLast(n => n > 10);
console.log(dernierGrand); // 15

// some() : Au moins un élément vérifie la condition
const aUnGrandNombre = nombres.some(n => n > 15);
console.log(aUnGrandNombre); // true (19 > 15)

// every() : Tous les éléments vérifient la condition
const tousPositifs = nombres.every(n => n > 0);
console.log(tousPositifs); // true

const tousGrands = nombres.every(n => n > 10);
console.log(tousGrands); // false (5, 8, 3, 7 ne sont pas > 10)
```

### Transformation et filtrage

```javascript
const produits = [
    { nom: "Laptop", prix: 899, categorie: "electronique" },
    { nom: "Souris", prix: 29, categorie: "electronique" },
    { nom: "Bureau", prix: 350, categorie: "meuble" },
    { nom: "Clavier", prix: 79, categorie: "electronique" },
    { nom: "Chaise", prix: 250, categorie: "meuble" },
    { nom: "Moniteur", prix: 450, categorie: "electronique" }
];

// map() : Transformer chaque élément en un nouveau tableau
const nomsSeuls = produits.map(p => p.nom);
console.log(nomsSeuls); // ["Laptop", "Souris", "Bureau", ...]

const prixTTC = produits.map(p => ({
    nom: p.nom,
    prixTTC: (p.prix * 1.2).toFixed(2) + "€"
}));
console.log(prixTTC);

// filter() : Créer un nouveau tableau avec les éléments qui passent le test
const electroniques = produits.filter(p => p.categorie === "electronique");
console.log(electroniques.length); // 4

const abordables = produits.filter(p => p.prix < 100);
console.log(abordables.map(p => p.nom)); // ["Souris", "Clavier"]

// reduce() : Réduire un tableau à une seule valeur
const totalPrix = produits.reduce((total, p) => total + p.prix, 0);
console.log(`Total : ${totalPrix}€`); // Total : 2057€

// Grouper par catégorie avec reduce
const parCategorie = produits.reduce((groupes, produit) => {
    const categorie = produit.categorie;
    if (!groupes[categorie]) {
        groupes[categorie] = []; // Créer le groupe s'il n'existe pas
    }
    groupes[categorie].push(produit);
    return groupes;
}, {});

console.log(parCategorie);
// {
//   electronique: [{ nom: "Laptop", ... }, ...],
//   meuble: [{ nom: "Bureau", ... }, ...]
// }

// Chaîner les méthodes — très puissant !
const resumeElectronique = produits
    .filter(p => p.categorie === "electronique")   // Garder les electroniques
    .map(p => ({ nom: p.nom, prix: p.prix }))       // Garder seulement nom et prix
    .sort((a, b) => a.prix - b.prix)                // Trier par prix croissant
    .map(p => `${p.nom} : ${p.prix}€`);             // Formater en chaîne

console.log(resumeElectronique);
// ["Souris : 29€", "Clavier : 79€", "Moniteur : 450€", "Laptop : 899€"]
```

### Tri et transformation

```javascript
// sort() : Trier un tableau (MODIFIE le tableau d'origine !)
const lettres = ["d", "a", "c", "b", "e"];
lettres.sort(); // Tri lexicographique par défaut
console.log(lettres); // ["a", "b", "c", "d", "e"]

// ⚠️ Tri numérique : TOUJOURS fournir une fonction de comparaison
const numeros = [10, 1, 21, 5, 3, 100, 15];
numeros.sort(); // ❌ Tri lexicographique : [1, 10, 100, 15, 21, 3, 5]
console.log(numeros); // Résultat incorrect !

numeros.sort((a, b) => a - b); // ✅ Tri numérique croissant
console.log(numeros); // [1, 3, 5, 10, 15, 21, 100]

numeros.sort((a, b) => b - a); // ✅ Tri numérique décroissant
console.log(numeros); // [100, 21, 15, 10, 5, 3, 1]

// Trier des objets
const employes = [
    { nom: "Charlie", salaire: 3000 },
    { nom: "Alice", salaire: 4500 },
    { nom: "Bob", salaire: 2800 }
];

employes.sort((a, b) => a.salaire - b.salaire); // Par salaire croissant
console.log(employes.map(e => `${e.nom}: ${e.salaire}€`));
// ["Bob: 2800€", "Charlie: 3000€", "Alice: 4500€"]

employes.sort((a, b) => a.nom.localeCompare(b.nom)); // Par nom alphabétique
console.log(employes.map(e => e.nom)); // ["Alice", "Bob", "Charlie"]

// reverse() : Inverser l'ordre
const arr = [1, 2, 3, 4, 5];
arr.reverse();
console.log(arr); // [5, 4, 3, 2, 1]

// flat() et flatMap()
const tableau2D = [[1, 2], [3, 4], [5, 6]];
console.log(tableau2D.flat()); // [1, 2, 3, 4, 5, 6]

const profond = [1, [2, [3, [4]]]];
console.log(profond.flat());    // [1, 2, [3, [4]]] (1 niveau)
console.log(profond.flat(2));   // [1, 2, 3, [4]]   (2 niveaux)
console.log(profond.flat(Infinity)); // [1, 2, 3, 4] (tous niveaux)

// slice() : Extraire une portion (ne modifie PAS l'original)
const animaux = ["chat", "chien", "lapin", "hamster", "perroquet"];
console.log(animaux.slice(1, 3)); // ["chien", "lapin"]
console.log(animaux.slice(-2));   // ["hamster", "perroquet"]
console.log(animaux.slice(0, 3)); // ["chat", "chien", "lapin"]
console.log(animaux);             // Inchangé !

// concat() et spread pour fusionner
const tab1 = [1, 2, 3];
const tab2 = [4, 5, 6];
const tab3 = [7, 8, 9];

const fusionConcat = tab1.concat(tab2, tab3);
console.log(fusionConcat); // [1, 2, 3, 4, 5, 6, 7, 8, 9]

const fusionSpread = [...tab1, ...tab2, ...tab3];
console.log(fusionSpread); // [1, 2, 3, 4, 5, 6, 7, 8, 9]

// join() : Convertir en chaîne
const mots = ["JavaScript", "est", "incroyable"];
console.log(mots.join(" "));  // "JavaScript est incroyable"
console.log(mots.join("-"));  // "JavaScript-est-incroyable"
console.log(mots.join(", ")); // "JavaScript, est, incroyable"

// Array.from() : Créer un tableau depuis un itérable
console.log(Array.from("bonjour")); // ["b", "o", "n", "j", "o", "u", "r"]
console.log(Array.from({ length: 5 }, (_, i) => i + 1)); // [1, 2, 3, 4, 5]
console.log(Array.from({ length: 5 }, (_, i) => i * i)); // [0, 1, 4, 9, 16]

// Array.of() : Créer un tableau avec des valeurs
console.log(Array.of(1, 2, 3)); // [1, 2, 3]
```

---

## 3. Les Objets JavaScript

### Création d'objets

```javascript
// Méthode 1 : Objet littéral (la plus courante)
const personne = {
    prenom: "Alice",
    nom: "Dupont",
    age: 28,
    email: "alice@example.com",
    adresse: {                           // Objet imbriqué
        rue: "12 rue de la Paix",
        ville: "Paris",
        codePostal: "75001"
    },
    hobbies: ["lecture", "cyclisme", "coding"], // Tableau comme valeur
    
    // Méthode (fonction dans un objet)
    sePresenter: function() {
        return `Je m'appelle ${this.prenom} ${this.nom}, j'ai ${this.age} ans.`;
    },
    
    // Méthode avec syntaxe ES6 (sans function)
    saluer() {
        return `Bonjour, je suis ${this.prenom} !`;
    }
};

// Accéder aux propriétés
console.log(personne.prenom);              // "Alice" (notation pointée)
console.log(personne["nom"]);              // "Dupont" (notation crochets)
console.log(personne.adresse.ville);       // "Paris"
console.log(personne.hobbies[1]);         // "cyclisme"
console.log(personne.sePresenter());       // "Je m'appelle Alice Dupont..."
console.log(personne.saluer());            // "Bonjour, je suis Alice !"

// Notation crochets : utile pour les clés dynamiques
const propriete = "email";
console.log(personne[propriete]); // "alice@example.com"

// Ajouter des propriétés
personne.telephone = "06 12 34 56 78";
personne["site_web"] = "https://alice.dev";

// Modifier des propriétés
personne.age = 29;

// Supprimer des propriétés
delete personne.telephone;

// Vérifier si une propriété existe
console.log("email" in personne);     // true
console.log("salaire" in personne);   // false
console.log(personne.hasOwnProperty("prenom")); // true
```

### Propriétés calculées et Shorthand

```javascript
// ES6 : Propriétés raccourcies (shorthand properties)
const prenom = "Bob";
const age = 30;
const ville = "Lyon";

// Ancienne syntaxe
const personne1 = { prenom: prenom, age: age, ville: ville };

// Nouvelle syntaxe (ES6 shorthand)
const personne2 = { prenom, age, ville }; // Même résultat !
console.log(personne2); // { prenom: "Bob", age: 30, ville: "Lyon" }

// Propriétés calculées (computed properties)
const champFormulaire = "email";
const valeurFormulaire = "bob@example.com";

const donnees = {
    [champFormulaire]: valeurFormulaire,  // La clé est calculée
    [`prefixe_${champFormulaire}`]: "user"
};
console.log(donnees); // { email: "bob@example.com", prefixe_email: "user" }

// Cas pratique : construire un objet dynamiquement
function creerConfig(...paires) {
    const config = {};
    for (const [cle, valeur] of paires) {
        config[cle] = valeur;
    }
    return config;
}

const config = creerConfig(
    ["port", 3000],
    ["host", "localhost"],
    ["debug", true]
);
console.log(config); // { port: 3000, host: "localhost", debug: true }
```

### Getters et Setters

```javascript
// Getters et Setters : contrôler l'accès aux propriétés
const rectangle = {
    _largeur: 10,  // Convention : _ indique une propriété "privée"
    _hauteur: 5,
    
    // Getter : propriété calculée accessible comme une propriété normale
    get aire() {
        return this._largeur * this._hauteur;
    },
    
    get perimetre() {
        return 2 * (this._largeur + this._hauteur);
    },
    
    // Setter : validation avant affectation
    set largeur(valeur) {
        if (valeur <= 0) {
            throw new Error("La largeur doit être positive !");
        }
        this._largeur = valeur;
    },
    
    get largeur() {
        return this._largeur;
    }
};

console.log(rectangle.aire);      // 50 (pas besoin d'appeler aire())
console.log(rectangle.perimetre); // 30

rectangle.largeur = 20;
console.log(rectangle.aire); // 100

try {
    rectangle.largeur = -5; // Lance une erreur
} catch (e) {
    console.error(e.message); // "La largeur doit être positive !"
}
```

---

## 4. Manipulation avancée des objets

### Méthodes Object

```javascript
const utilisateur = {
    prenom: "Alice",
    nom: "Dupont",
    age: 28,
    role: "admin"
};

// Object.keys() : Tableau des clés
const cles = Object.keys(utilisateur);
console.log(cles); // ["prenom", "nom", "age", "role"]

// Object.values() : Tableau des valeurs
const valeurs = Object.values(utilisateur);
console.log(valeurs); // ["Alice", "Dupont", 28, "admin"]

// Object.entries() : Tableau de paires [clé, valeur]
const entrees = Object.entries(utilisateur);
console.log(entrees);
// [["prenom", "Alice"], ["nom", "Dupont"], ["age", 28], ["role", "admin"]]

// Parcourir avec entries
for (const [cle, valeur] of Object.entries(utilisateur)) {
    console.log(`${cle} : ${valeur}`);
}

// Object.assign() : Fusionner des objets
const base = { nom: "Produit", prix: 0, stock: 0 };
const updates = { prix: 29.99, stock: 100 };
const produit = Object.assign({}, base, updates); // {} = copie, ne modifie pas base
console.log(produit); // { nom: "Produit", prix: 29.99, stock: 100 }

// Spread operator pour fusionner (ES6, recommandé)
const produit2 = { ...base, ...updates };
console.log(produit2); // Même résultat

// Object.freeze() : Rendre un objet immuable
const CONFIG = Object.freeze({
    API_URL: "https://api.example.com",
    VERSION: "1.0.0",
    MAX_RETRY: 3
});

CONFIG.API_URL = "https://autre.com"; // Silencieusement ignoré
console.log(CONFIG.API_URL); // "https://api.example.com" — inchangé !

// Object.fromEntries() : Créer un objet depuis des entrées (ES2019)
const tableauEntrees = [["a", 1], ["b", 2], ["c", 3]];
const objetDuTableau = Object.fromEntries(tableauEntrees);
console.log(objetDuTableau); // { a: 1, b: 2, c: 3 }

// Transformation pratique
const prixHT = { pomme: 1.50, banane: 0.80, orange: 2.20 };
const prixTTC = Object.fromEntries(
    Object.entries(prixHT).map(([fruit, prix]) => [fruit, (prix * 1.055).toFixed(2)])
);
console.log(prixTTC); // { pomme: "1.58", banane: "0.84", orange: "2.32" }

// Copie superficielle vs copie profonde
const original = {
    nom: "Alice",
    adresse: { ville: "Paris" },
    hobbies: ["lecture", "coding"]
};

// Copie superficielle (shallow copy)
const copieSuperficielle = { ...original };
copieSuperficielle.nom = "Bob";       // Modifie seulement la copie ✅
copieSuperficielle.adresse.ville = "Lyon"; // ❌ Modifie AUSSI l'original !
// (l'adresse est partagée par référence)

console.log(original.nom);             // "Alice" — non modifié ✅
console.log(original.adresse.ville);   // "Lyon" — modifié ❌

// Copie profonde (deep copy) — ES2023 ou JSON hack
const copieProfondeJSON = JSON.parse(JSON.stringify(original));
// ⚠️ Limitation : ne fonctionne pas avec les fonctions, undefined, Date...

// structuredClone() — ES2022, recommandé
const copieProfonde = structuredClone(original);
copieProfonde.adresse.ville = "Marseille";
console.log(original.adresse.ville); // "Lyon" — non modifié ✅
```

### Destructuring des objets et tableaux

```javascript
// Destructuring de tableau
const couleurs = ["rouge", "vert", "bleu", "jaune", "violet"];

const [premiere, deuxieme, troisieme] = couleurs;
console.log(premiere);  // "rouge"
console.log(deuxieme);  // "vert"
console.log(troisieme); // "bleu"

// Ignorer des éléments
const [, , troisieme2, , cinquieme] = couleurs;
console.log(troisieme2); // "bleu"
console.log(cinquieme);  // "violet"

// Rest dans le destructuring
const [head, ...tail] = couleurs;
console.log(head); // "rouge"
console.log(tail); // ["vert", "bleu", "jaune", "violet"]

// Valeurs par défaut
const [a = 0, b = 0, c = 0, d = 0, e = 0, f = 99] = [1, 2, 3];
console.log(f); // 99 (valeur par défaut car pas de 6ème élément)

// Échanger deux variables
let x = 5, y = 10;
[x, y] = [y, x]; // Échange élégant !
console.log(x, y); // 10, 5

// Destructuring d'objet
const personne = {
    prenom: "Alice",
    nom: "Dupont",
    age: 28,
    ville: "Paris",
    role: "admin"
};

const { prenom, age } = personne;
console.log(prenom); // "Alice"
console.log(age);    // 28

// Renommer lors du destructuring
const { prenom: prenomAliase, nom: nomAliase } = personne;
console.log(prenomAliase); // "Alice"
console.log(nomAliase);    // "Dupont"

// Valeurs par défaut dans le destructuring
const { role = "utilisateur", salaire = 0 } = personne;
console.log(role);    // "admin" (existe dans l'objet)
console.log(salaire); // 0 (valeur par défaut — pas dans l'objet)

// Rest dans le destructuring d'objet
const { prenom: p, ...reste } = personne;
console.log(p);     // "Alice"
console.log(reste); // { nom: "Dupont", age: 28, ville: "Paris", role: "admin" }

// Destructuring imbriqué
const utilisateur = {
    nom: "Bob",
    adresse: {
        rue: "5 avenue des Champs",
        ville: "Paris",
        codePostal: "75008"
    },
    contacts: ["email@ex.com", "+33612345678"]
};

const { nom, adresse: { ville, codePostal }, contacts: [email] } = utilisateur;
console.log(nom);        // "Bob"
console.log(ville);      // "Paris"
console.log(codePostal); // "75008"
console.log(email);      // "email@ex.com"

// Destructuring dans les paramètres de fonction
function afficherPersomne({ prenom, age, ville = "Non précisée" }) {
    console.log(`${prenom}, ${age} ans, ${ville}`);
}

afficherPersomne(personne); // "Alice, 28 ans, Paris"
afficherPersomne({ prenom: "Bob", age: 30 }); // "Bob, 30 ans, Non précisée"
```

---

## 5. Exercices pratiques

### Exercice 1 — Traitement de données d'une librairie

```javascript
// Données d'une librairie
const livres = [
    { titre: "JavaScript: The Good Parts", auteur: "Crockford", prix: 24.99, genre: "tech", note: 4.2 },
    { titre: "Clean Code", auteur: "Martin", prix: 34.99, genre: "tech", note: 4.8 },
    { titre: "Harry Potter T1", auteur: "Rowling", prix: 14.99, genre: "fiction", note: 4.9 },
    { titre: "Le Petit Prince", auteur: "Exupéry", prix: 9.99, genre: "fiction", note: 4.7 },
    { titre: "Design Patterns", auteur: "GoF", prix: 49.99, genre: "tech", note: 4.5 },
    { titre: "1984", auteur: "Orwell", prix: 12.99, genre: "fiction", note: 4.6 }
];

// 1. Trouver tous les livres tech
const livresTech = livres.filter(l => l.genre === "tech");
console.log("Livres tech :", livresTech.map(l => l.titre));

// 2. Trier par note décroissante
const parNote = [...livres].sort((a, b) => b.note - a.note);
console.log("Top livres :", parNote.slice(0, 3).map(l => `${l.titre} (${l.note})`));

// 3. Prix moyen par genre
const prixParGenre = livres.reduce((acc, livre) => {
    if (!acc[livre.genre]) acc[livre.genre] = { total: 0, count: 0 };
    acc[livre.genre].total += livre.prix;
    acc[livre.genre].count++;
    return acc;
}, {});

for (const [genre, data] of Object.entries(prixParGenre)) {
    console.log(`Prix moyen ${genre}: ${(data.total / data.count).toFixed(2)}€`);
}

// 4. Valeur totale du stock
const valeurTotale = livres.reduce((total, l) => total + l.prix, 0);
console.log(`Valeur totale: ${valeurTotale.toFixed(2)}€`);
```

### Exercice 2 — Gestion d'un carnet de contacts

```javascript
// Système de gestion de contacts
class CarnetContacts {
    constructor() {
        this.contacts = [];
    }
    
    ajouter(contact) {
        const id = Date.now();
        this.contacts.push({ id, ...contact });
        return id;
    }
    
    rechercher(terme) {
        const t = terme.toLowerCase();
        return this.contacts.filter(c => 
            c.nom.toLowerCase().includes(t) ||
            c.email.toLowerCase().includes(t)
        );
    }
    
    supprimer(id) {
        const avant = this.contacts.length;
        this.contacts = this.contacts.filter(c => c.id !== id);
        return this.contacts.length < avant;
    }
    
    parLettre() {
        return this.contacts.reduce((groupes, contact) => {
            const lettre = contact.nom[0].toUpperCase();
            if (!groupes[lettre]) groupes[lettre] = [];
            groupes[lettre].push(contact);
            return groupes;
        }, {});
    }
}

const carnet = new CarnetContacts();

const id1 = carnet.ajouter({ nom: "Alice Dupont", email: "alice@example.com", tel: "0612345678" });
const id2 = carnet.ajouter({ nom: "Bob Martin", email: "bob@example.com", tel: "0623456789" });
carnet.ajouter({ nom: "Alice Bernard", email: "alice.b@example.com", tel: "0634567890" });

console.log("Recherche 'alice' :", carnet.rechercher("alice").map(c => c.nom));
// ["Alice Dupont", "Alice Bernard"]

console.log("Par lettre :", Object.keys(carnet.parLettre()));
// ["A", "B"]

carnet.supprimer(id1);
console.log("Après suppression :", carnet.contacts.length); // 2
```

---

## 📚 Ressources

- [MDN — Array](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN — Object](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Object)
- [MDN — Destructuring](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [JavaScript.info — Tableaux](https://fr.javascript.info/array)
- [JavaScript.info — Objets](https://fr.javascript.info/object)

---

**Suite du cours :** [07 — Programmation Orientée Objet →](../07-oop/README.md)
