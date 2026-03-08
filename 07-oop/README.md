# 07 — Programmation Orientée Objet (POO)

> **Niveau :** Intermédiaire  
> **Durée estimée :** 5 heures  
> **Prérequis :** Section 06

---

## Table des matières

1. [Introduction à la POO](#1-introduction-à-la-poo)
2. [Prototypes JavaScript](#2-prototypes-javascript)
3. [Classes ES6](#3-classes-es6)
4. [Héritage](#4-héritage)
5. [Encapsulation](#5-encapsulation)
6. [Polymorphisme](#6-polymorphisme)
7. [Patterns avancés](#7-patterns-avancés)
8. [Exercices pratiques](#8-exercices-pratiques)

---

## 1. Introduction à la POO

### Pourquoi la POO ?

La **Programmation Orientée Objet** est un paradigme qui organise le code autour d'**objets** qui combinent **données** (propriétés) et **comportements** (méthodes).

```
┌────────────────────────────────────────────┐
│              OBJET : Voiture                │
│                                             │
│  PROPRIÉTÉS (données)                       │
│  ─────────────────────                      │
│  marque     = "Toyota"                      │
│  modèle     = "Camry"                       │
│  vitesse    = 0                             │
│  carburant  = 100%                          │
│                                             │
│  MÉTHODES (comportements)                   │
│  ─────────────────────────                  │
│  démarrer()                                 │
│  accélérer(km/h)                            │
│  freiner()                                  │
│  faireLePoint()                             │
└────────────────────────────────────────────┘
```

**Avantages de la POO :**
- **Réutilisabilité** : créer plusieurs instances d'une classe
- **Maintenabilité** : modifier une classe met à jour toutes ses instances
- **Organisation** : code logiquement structuré
- **Encapsulation** : cacher les détails d'implémentation

---

## 2. Prototypes JavaScript

### Comprendre les prototypes

JavaScript est un langage **basé sur les prototypes**. Chaque objet a un prototype — un autre objet dont il hérite des propriétés et méthodes.

```javascript
// Tout objet a un prototype
const tableau = [1, 2, 3];
console.log(Object.getPrototypeOf(tableau) === Array.prototype); // true
// C'est pourquoi tableau.push(), tableau.map() etc. fonctionnent !

// La chaîne de prototypes
// tableau → Array.prototype → Object.prototype → null

// Créer des objets avec Object.create()
const vehicule = {
    type: "inconnu",
    demarrer() {
        console.log(`${this.type} démarre !`);
    },
    arreter() {
        console.log(`${this.type} s'arrête.`);
    }
};

// voiture hérite de vehicule
const voiture = Object.create(vehicule);
voiture.type = "voiture";
voiture.marque = "Toyota";

voiture.demarrer(); // "voiture démarre !" (méthode héritée)
console.log(voiture.marque); // "Toyota" (propriété propre)

// Fonctions constructeurs (ancienne méthode, avant ES6)
function Animal(nom, son) {
    // 'this' pointe vers la nouvelle instance
    this.nom = nom;
    this.son = son;
}

// Ajouter des méthodes via prototype (partagées par toutes les instances)
Animal.prototype.parler = function() {
    console.log(`${this.nom} fait "${this.son}"`);
};

Animal.prototype.toString = function() {
    return `Animal(${this.nom})`;
};

// Créer des instances avec 'new'
const chien = new Animal("Rex", "Woof");
const chat = new Animal("Miaou", "Miaaou");

chien.parler(); // "Rex fait "Woof""
chat.parler();  // "Miaou fait "Miaaou""

// Les méthodes sont partagées, pas dupliquées
console.log(chien.parler === chat.parler); // true — même référence !

// Vérifier l'héritage
console.log(chien instanceof Animal);       // true
console.log(chien.hasOwnProperty("nom"));   // true (propriété propre)
console.log(chien.hasOwnProperty("parler")); // false (héritée du prototype)
```

---

## 3. Classes ES6

### Syntaxe des classes

Les **classes ES6** sont du "sucre syntaxique" au-dessus des prototypes. Elles rendent le code plus lisible et familier pour les développeurs venant d'autres langages.

```javascript
class Animal {
    // Le constructeur est appelé lors de la création avec 'new'
    constructor(nom, son) {
        this.nom = nom;    // Propriété d'instance
        this.son = son;
        this._energie = 100; // Convention _ = propriété "privée"
    }
    
    // Méthode d'instance (placée sur le prototype)
    parler() {
        if (this._energie <= 0) {
            console.log(`${this.nom} est trop fatigué pour parler.`);
            return;
        }
        console.log(`${this.nom} fait "${this.son}"`);
        this._energie -= 10;
    }
    
    manger(aliment) {
        console.log(`${this.nom} mange ${aliment}.`);
        this._energie += 30;
        if (this._energie > 100) this._energie = 100;
    }
    
    // Getter
    get energie() {
        return this._energie;
    }
    
    // Setter
    set energie(valeur) {
        if (valeur < 0) valeur = 0;
        if (valeur > 100) valeur = 100;
        this._energie = valeur;
    }
    
    // Méthode statique (appartient à la classe, pas aux instances)
    static creerDepuisObjet({ nom, son }) {
        return new Animal(nom, son);
    }
    
    // toString pour représentation textuelle
    toString() {
        return `${this.nom} (énergie: ${this._energie}%)`;
    }
}

// Créer des instances
const chien = new Animal("Rex", "Woof");
const chat = new Animal("Whiskers", "Miaou");

chien.parler();           // "Rex fait "Woof""
chien.manger("croquettes"); // "Rex mange croquettes."
console.log(chien.energie); // Utilise le getter

// Méthode statique
const perroquet = Animal.creerDepuisObjet({ nom: "Coco", son: "Cocoriiiico" });
perroquet.parler(); // "Coco fait "Cocoriiiico""

// Propriétés de classe (statiques)
class Compteur {
    static #total = 0; // Propriété statique privée (ES2022)
    
    constructor() {
        Compteur.#total++;
        this.id = Compteur.#total;
    }
    
    static getTotal() {
        return Compteur.#total;
    }
}

const c1 = new Compteur();
const c2 = new Compteur();
const c3 = new Compteur();

console.log(c1.id, c2.id, c3.id); // 1, 2, 3
console.log(Compteur.getTotal()); // 3
```

---

## 4. Héritage

### extends et super

```javascript
// Classe de base (Parent)
class Vehicule {
    constructor(marque, modele, annee) {
        this.marque = marque;
        this.modele = modele;
        this.annee = annee;
        this.vitesse = 0;
        this.enMarche = false;
    }
    
    demarrer() {
        this.enMarche = true;
        console.log(`${this.marque} ${this.modele} démarre. 🔑`);
    }
    
    arreter() {
        this.enMarche = false;
        this.vitesse = 0;
        console.log(`${this.marque} ${this.modele} s'arrête. 🛑`);
    }
    
    accelerer(kmh) {
        if (!this.enMarche) {
            console.log("Démarrez d'abord !");
            return;
        }
        this.vitesse += kmh;
        console.log(`${this.marque} accélère à ${this.vitesse} km/h.`);
    }
    
    toString() {
        return `${this.annee} ${this.marque} ${this.modele}`;
    }
}

// Classe enfant (Hérite de Vehicule)
class Voiture extends Vehicule {
    constructor(marque, modele, annee, nombrePortes) {
        super(marque, modele, annee); // OBLIGATOIRE : appeler le constructeur parent
        this.nombrePortes = nombrePortes;
        this.estConvertible = false;
    }
    
    // Nouvelle méthode spécifique à Voiture
    klaxonner() {
        console.log(`${this.marque} fait "Tùùùt ! 📯"`);
    }
    
    // Surcharge de méthode (override)
    toString() {
        return `${super.toString()} (${this.nombrePortes} portes)`;
        // super.toString() appelle la méthode parent
    }
}

class Moto extends Vehicule {
    constructor(marque, modele, annee, typeMoteur) {
        super(marque, modele, annee);
        this.typeMoteur = typeMoteur;
        this.casque = false;
    }
    
    mettreLesCasque() {
        this.casque = true;
        console.log("Casque mis ! ⛑️");
    }
    
    // Surcharge de demarrer
    demarrer() {
        if (!this.casque) {
            console.log("⚠️ Mettez votre casque d'abord !");
            return;
        }
        super.demarrer(); // Appelle demarrer() du parent
        console.log("La moto fait VRAOUM ! 🏍️");
    }
}

class CamionElectrique extends Vehicule {
    constructor(marque, modele, annee, capaciteCharge, autonomie) {
        super(marque, modele, annee);
        this.capaciteCharge = capaciteCharge; // en tonnes
        this.autonomie = autonomie;            // en km
        this.niveauBatterie = 100;
    }
    
    charger(pourcentage) {
        this.niveauBatterie = Math.min(100, this.niveauBatterie + pourcentage);
        console.log(`Batterie chargée : ${this.niveauBatterie}%`);
    }
    
    toString() {
        return `${super.toString()} [Électrique, ${this.autonomie}km]`;
    }
}

// Utilisation
const tesla = new Voiture("Tesla", "Model 3", 2023, 4);
const harley = new Moto("Harley-Davidson", "Sportster", 2022, "V-Twin");
const camion = new CamionElectrique("Volvo", "FH Electric", 2024, 25, 500);

tesla.demarrer();
tesla.accelerer(60);
tesla.klaxonner();
console.log(tesla.toString()); // "2023 Tesla Model 3 (4 portes)"

harley.demarrer(); // ⚠️ Mettez votre casque d'abord !
harley.mettreLesCasque();
harley.demarrer(); // Démarre avec le son VRAOUM

console.log(camion.toString()); // "2024 Volvo FH Electric [Électrique, 500km]"

// Vérifier l'héritage
console.log(tesla instanceof Voiture);  // true
console.log(tesla instanceof Vehicule); // true (héritage)
console.log(tesla instanceof Moto);     // false

// Chaîne d'héritage
class A { }
class B extends A { }
class C extends B { }

const c = new C();
console.log(c instanceof C); // true
console.log(c instanceof B); // true
console.log(c instanceof A); // true
```

---

## 5. Encapsulation

```javascript
// Encapsulation avec les champs privés (#) — ES2022
class CompteBancaire {
    #solde;          // Champ privé — inaccessible hors de la classe
    #historique;
    #proprietaire;
    
    constructor(proprietaire, soldeInitial = 0) {
        this.#proprietaire = proprietaire;
        this.#solde = soldeInitial;
        this.#historique = [];
        this.#enregistrerTransaction("Ouverture du compte", soldeInitial);
    }
    
    // Méthode privée
    #enregistrerTransaction(description, montant) {
        this.#historique.push({
            date: new Date().toISOString(),
            description,
            montant,
            soldeApres: this.#solde
        });
    }
    
    #validerMontant(montant) {
        if (typeof montant !== "number" || isNaN(montant)) {
            throw new TypeError("Le montant doit être un nombre");
        }
        if (montant <= 0) {
            throw new RangeError("Le montant doit être positif");
        }
    }
    
    // Méthodes publiques
    deposer(montant) {
        this.#validerMontant(montant);
        this.#solde += montant;
        this.#enregistrerTransaction("Dépôt", montant);
        console.log(`✅ Dépôt de ${montant}€. Nouveau solde : ${this.#solde}€`);
        return this;
    }
    
    retirer(montant) {
        this.#validerMontant(montant);
        if (montant > this.#solde) {
            throw new Error(`Solde insuffisant. Disponible : ${this.#solde}€`);
        }
        this.#solde -= montant;
        this.#enregistrerTransaction("Retrait", -montant);
        console.log(`✅ Retrait de ${montant}€. Nouveau solde : ${this.#solde}€`);
        return this;
    }
    
    virement(montant, autreCompte) {
        this.retirer(montant);
        autreCompte.deposer(montant);
        console.log(`💸 Virement de ${montant}€ vers ${autreCompte.proprietaire}`);
    }
    
    get solde() {
        return this.#solde;
    }
    
    get proprietaire() {
        return this.#proprietaire;
    }
    
    afficherHistorique() {
        console.log(`\n=== Historique de ${this.#proprietaire} ===`);
        this.#historique.forEach(t => {
            const signe = t.montant > 0 ? "+" : "";
            console.log(`${t.date.slice(0, 10)} | ${t.description.padEnd(20)} | ${signe}${t.montant}€ | Solde: ${t.soldeApres}€`);
        });
    }
}

const compteAlice = new CompteBancaire("Alice Dupont", 1000);
const compteBob = new CompteBancaire("Bob Martin", 500);

compteAlice.deposer(500).deposer(200); // Chaînage !
compteAlice.retirer(150);
compteAlice.virement(300, compteBob);

compteAlice.afficherHistorique();

// Tentative d'accès au solde privé
// console.log(compteAlice.#solde); // SyntaxError ❌ — inaccessible !
console.log(compteAlice.solde); // ✅ Via le getter public
```

---

## 6. Polymorphisme

```javascript
// Polymorphisme : même interface, comportements différents

class Forme {
    constructor(couleur = "rouge") {
        this.couleur = couleur;
    }
    
    // Méthode à surcharger dans chaque sous-classe
    aire() {
        throw new Error("La méthode aire() doit être implémentée !");
    }
    
    perimetre() {
        throw new Error("La méthode perimetre() doit être implémentée !");
    }
    
    decrire() {
        return `${this.constructor.name} ${this.couleur} — Aire: ${this.aire().toFixed(2)}, Périmètre: ${this.perimetre().toFixed(2)}`;
    }
}

class Cercle extends Forme {
    constructor(rayon, couleur) {
        super(couleur);
        this.rayon = rayon;
    }
    
    aire() {
        return Math.PI * this.rayon ** 2;
    }
    
    perimetre() {
        return 2 * Math.PI * this.rayon;
    }
}

class Rectangle extends Forme {
    constructor(largeur, hauteur, couleur) {
        super(couleur);
        this.largeur = largeur;
        this.hauteur = hauteur;
    }
    
    aire() {
        return this.largeur * this.hauteur;
    }
    
    perimetre() {
        return 2 * (this.largeur + this.hauteur);
    }
}

class Triangle extends Forme {
    constructor(a, b, c, couleur) {
        super(couleur);
        this.a = a;
        this.b = b;
        this.c = c;
    }
    
    perimetre() {
        return this.a + this.b + this.c;
    }
    
    // Formule de Héron
    aire() {
        const s = this.perimetre() / 2;
        return Math.sqrt(s * (s - this.a) * (s - this.b) * (s - this.c));
    }
}

// Polymorphisme en action : même appel, résultats différents
const formes = [
    new Cercle(5, "rouge"),
    new Rectangle(4, 6, "bleu"),
    new Triangle(3, 4, 5, "vert"),
    new Cercle(3, "jaune"),
    new Rectangle(10, 2, "violet")
];

// Appel polymorphe : on appelle aire() sur toutes les formes
// sans se soucier de leur type !
for (const forme of formes) {
    console.log(forme.decrire());
}

// Calculer l'aire totale
const aireTotale = formes.reduce((total, f) => total + f.aire(), 0);
console.log(`\nAire totale : ${aireTotale.toFixed(2)}`);

// Trier par aire
formes.sort((a, b) => a.aire() - b.aire());
console.log("\nFormes triées par aire (croissant) :");
formes.forEach(f => console.log(`  ${f.constructor.name}: ${f.aire().toFixed(2)}`));
```

---

## 7. Patterns avancés

### Singleton

```javascript
// Singleton : une seule instance de la classe
class ConfigurationApp {
    static #instance = null;
    
    #config;
    
    constructor() {
        if (ConfigurationApp.#instance) {
            return ConfigurationApp.#instance;
        }
        
        this.#config = {
            apiUrl: "https://api.example.com",
            version: "1.0.0",
            debug: false
        };
        
        ConfigurationApp.#instance = this;
    }
    
    get(cle) {
        return this.#config[cle];
    }
    
    set(cle, valeur) {
        this.#config[cle] = valeur;
    }
}

const config1 = new ConfigurationApp();
const config2 = new ConfigurationApp();

console.log(config1 === config2); // true — même instance !
config1.set("debug", true);
console.log(config2.get("debug")); // true — même objet !
```

### Factory Pattern

```javascript
// Factory : créer des objets sans 'new' directement
class UtilisateurFactory {
    static creer(type, donnees) {
        switch (type) {
            case "admin":
                return { ...donnees, role: "admin", permissions: ["read", "write", "delete", "admin"] };
            case "moderateur":
                return { ...donnees, role: "moderateur", permissions: ["read", "write", "delete"] };
            case "utilisateur":
                return { ...donnees, role: "utilisateur", permissions: ["read", "write"] };
            default:
                throw new Error(`Type inconnu : ${type}`);
        }
    }
}

const admin = UtilisateurFactory.creer("admin", { nom: "Alice", email: "alice@ex.com" });
const user = UtilisateurFactory.creer("utilisateur", { nom: "Bob", email: "bob@ex.com" });

console.log(admin);  // { nom: "Alice", ..., role: "admin", permissions: [...] }
console.log(user.permissions); // ["read", "write"]
```

---

## 8. Exercices pratiques

### Exercice — Système de gestion d'une école

```javascript
// Corrigé complet
class Personne {
    constructor(nom, prenom, dateNaissance) {
        this.nom = nom;
        this.prenom = prenom;
        this.dateNaissance = new Date(dateNaissance);
    }
    
    get age() {
        const maintenant = new Date();
        return maintenant.getFullYear() - this.dateNaissance.getFullYear();
    }
    
    toString() {
        return `${this.prenom} ${this.nom}`;
    }
}

class Etudiant extends Personne {
    #notes = {};
    
    constructor(nom, prenom, dateNaissance, numeroEtudiant) {
        super(nom, prenom, dateNaissance);
        this.numeroEtudiant = numeroEtudiant;
    }
    
    ajouterNote(matiere, note) {
        if (note < 0 || note > 20) throw new RangeError("Note invalide");
        if (!this.#notes[matiere]) this.#notes[matiere] = [];
        this.#notes[matiere].push(note);
    }
    
    moyennePar(matiere) {
        const notes = this.#notes[matiere];
        if (!notes || notes.length === 0) return null;
        return notes.reduce((a, b) => a + b, 0) / notes.length;
    }
    
    get moyenne() {
        const matieres = Object.keys(this.#notes);
        if (matieres.length === 0) return 0;
        const total = matieres.reduce((sum, m) => sum + this.moyennePar(m), 0);
        return total / matieres.length;
    }
    
    get mention() {
        const moy = this.moyenne;
        if (moy >= 16) return "Très bien";
        if (moy >= 14) return "Bien";
        if (moy >= 12) return "Assez bien";
        if (moy >= 10) return "Passable";
        return "Insuffisant";
    }
    
    bulletin() {
        console.log(`\n=== Bulletin de ${this} ===`);
        for (const [matiere, notes] of Object.entries(this.#notes)) {
            const moy = this.moyennePar(matiere);
            console.log(`${matiere.padEnd(20)} : ${moy.toFixed(2)}/20`);
        }
        console.log(`${"Moyenne générale".padEnd(20)} : ${this.moyenne.toFixed(2)}/20 (${this.mention})`);
    }
}

class Professeur extends Personne {
    constructor(nom, prenom, dateNaissance, matiere) {
        super(nom, prenom, dateNaissance);
        this.matiere = matiere;
        this.classes = [];
    }
    
    noterEtudiant(etudiant, note) {
        etudiant.ajouterNote(this.matiere, note);
        console.log(`${this} a noté ${etudiant} : ${note}/20 en ${this.matiere}`);
    }
}

// Test
const alice = new Etudiant("Dupont", "Alice", "2003-05-15", "E001");
const prof_maths = new Professeur("Dupuis", "Pierre", "1975-03-20", "Mathématiques");
const prof_info = new Professeur("Lambert", "Sophie", "1980-07-10", "Informatique");

prof_maths.noterEtudiant(alice, 15);
prof_maths.noterEtudiant(alice, 17);
prof_maths.noterEtudiant(alice, 14);
prof_info.noterEtudiant(alice, 19);
prof_info.noterEtudiant(alice, 18);

alice.bulletin();
console.log(`\nÂge de ${alice} : ${alice.age} ans`);
```

---

## 📚 Ressources

- [MDN — Classes JavaScript](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Classes)
- [MDN — Héritage et prototype](https://developer.mozilla.org/fr/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)
- [JavaScript.info — Classes](https://fr.javascript.info/classes)
- [JavaScript.info — Prototypes](https://fr.javascript.info/prototype-inheritance)

---

**Suite du cours :** [08 — Manipulation du DOM →](../08-dom/README.md)
