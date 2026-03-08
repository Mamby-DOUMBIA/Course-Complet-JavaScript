# 📋 Cheatsheet JavaScript Complet

> Référence rapide de toutes les notions du cours

---

## Variables

```javascript
var   vieille  = "ancienne" // ❌ À éviter
let   modifiable = "change" // ✅ Variable modifiable
const CONSTANTE  = "fixe"   // ✅ Valeur fixe (par défaut)
```

## Types de données

```javascript
// Primitifs
typeof 42           // "number"
typeof "texte"      // "string"
typeof true         // "boolean"
typeof undefined    // "undefined"
typeof null         // "object" (bug historique)
typeof Symbol()     // "symbol"
typeof 42n          // "bigint"

// Vérifications
Number.isNaN(NaN)   // true
Array.isArray([])   // true
```

## Opérateurs essentiels

```javascript
// Arithmétiques
+  -  *  /  %  **      // 10 % 3 = 1 / 2**10 = 1024

// Comparaison (TOUJOURS utiliser ===)
===  !==  <  >  <=  >=

// Logiques
&&  ||  !

// Ternaire
condition ? siVrai : siFaux

// Nullish coalescing (null ou undefined seulement)
valeur ?? "défaut"

// Optional chaining
obj?.prop?.sousProps  // undefined si obj est null
```

## Strings

```javascript
const s = "Bonjour le monde";
s.length              // 17
s.toUpperCase()       // "BONJOUR LE MONDE"
s.includes("monde")   // true
s.startsWith("Bon")   // true
s.slice(8, 10)        // "le"
s.split(" ")          // ["Bonjour", "le", "monde"]
s.replace("monde","JS")// "Bonjour le JS"
s.trim()              // Supprime espaces début/fin
s.padStart(20, "0")   // Complète à gauche

// Template literals
`Bonjour ${nom}, tu as ${age} ans.`
```

## Arrays (Tableaux)

```javascript
const arr = [1, 2, 3, 4, 5];

// Modifier
arr.push(6)           // Ajouter fin    → [1,2,3,4,5,6]
arr.pop()             // Supprimer fin  → retourne 6
arr.unshift(0)        // Ajouter début  → [0,1,2,3,4,5]
arr.shift()           // Supprimer début→ retourne 0
arr.splice(1, 2)      // Sup. 2 depuis index 1
arr.splice(1, 0, "a") // Insérer "a" à index 1

// Ne modifient PAS l'original
arr.slice(1, 3)       // Sous-tableau [2, 3]
arr.concat([6, 7])    // Fusion
[...arr, 6, 7]        // Fusion (spread)

// Recherche
arr.indexOf(3)         // 2 (index)
arr.includes(3)        // true
arr.find(n => n > 3)   // 4 (premier)
arr.findIndex(n => n > 3) // 3

// Itération
arr.forEach(n => console.log(n))
arr.map(n => n * 2)    // [2, 4, 6, 8, 10] — transformer
arr.filter(n => n > 2) // [3, 4, 5] — filtrer
arr.reduce((acc, n) => acc + n, 0) // 15 — accumuler
arr.some(n => n > 4)   // true
arr.every(n => n > 0)  // true

// Tri
arr.sort((a, b) => a - b) // ⚠️ Modifie l'original !
[...arr].sort((a, b) => a - b) // ✅ Copie + tri
arr.reverse()          // ⚠️ Modifie l'original !

// Créer
Array.from({ length: 5 }, (_, i) => i) // [0,1,2,3,4]
Array.from("abc")      // ["a","b","c"]
```

## Objects (Objets)

```javascript
const obj = { nom: "Alice", age: 28 };

// Accès
obj.nom              // "Alice"
obj["nom"]           // "Alice"
obj?.adresse?.ville  // undefined (pas d'erreur)

// Modifier
obj.email = "alice@ex.com"  // Ajouter
delete obj.age              // Supprimer

// Méthodes Object
Object.keys(obj)     // ["nom", "age"]
Object.values(obj)   // ["Alice", 28]
Object.entries(obj)  // [["nom","Alice"],["age",28]]
Object.assign({}, obj, { age: 29 }) // Fusionner
{ ...obj, age: 29 }  // Fusionner (spread)
Object.freeze(obj)   // Rendre immuable
Object.fromEntries([["a",1],["b",2]]) // {a:1,b:2}

// Destructuring
const { nom, age } = obj
const { nom: prenom, age: annees = 0 } = obj
const { nom, ...reste } = obj
```

## Functions (Fonctions)

```javascript
// Déclaration (hoistée)
function additionner(a, b) { return a + b; }

// Expression (non hoistée)
const multiplier = function(a, b) { return a * b; };

// Arrow function
const diviser = (a, b) => a / b;
const carre = n => n ** 2;
const direBonjour = () => "Bonjour !";

// Paramètres par défaut
function saluer(nom, message = "Bonjour") { ... }

// Rest parameters
function somme(...nombres) { return nombres.reduce((a, b) => a + b, 0); }

// Destructuring dans les params
function afficher({ nom, age }) { ... }
```

## Classes

```javascript
class Animal {
    #vie;  // Champ privé

    constructor(nom, vie = 100) {
        this.nom = nom;
        this.#vie = vie;
    }

    get vie() { return this.#vie; }

    parler() { return `${this.nom} parle`; }

    static creer(nom) { return new Animal(nom); }
}

class Chien extends Animal {
    constructor(nom, race) {
        super(nom);  // OBLIGATOIRE
        this.race = race;
    }

    parler() {
        return `${super.parler()} : Woof!`;
    }
}

const rex = new Chien("Rex", "Labrador");
rex instanceof Chien   // true
rex instanceof Animal  // true
```

## DOM

```javascript
// Sélection
document.getElementById("id")
document.querySelector(".classe")        // Premier
document.querySelectorAll("balise")      // Tous (NodeList)
element.closest(".parent")              // Ancêtre plus proche

// Contenu
element.textContent = "Texte sûr"       // ✅ Sûr
element.innerHTML = "<b>HTML</b>"       // ⚠️ Risque XSS

// Attributs
element.getAttribute("href")
element.setAttribute("href", "url")
element.removeAttribute("disabled")
element.dataset.monAttribut             // data-mon-attribut

// Classes
element.classList.add("active")
element.classList.remove("hidden")
element.classList.toggle("open")
element.classList.contains("active")   // true/false

// Créer / insérer
const el = document.createElement("div")
parent.appendChild(el)                 // Fin
parent.prepend(el)                     // Début
reference.before(el)                   // Avant
reference.after(el)                    // Après
el.remove()                            // Supprimer
```

## Événements

```javascript
// Écouter
element.addEventListener("click", handler)
element.addEventListener("click", handler, { once: true })  // Une fois
element.removeEventListener("click", handler)

// Événements courants
// click, dblclick, mouseenter, mouseleave, mousemove
// keydown, keyup, keypress
// input, change, submit, focus, blur
// scroll, resize
// DOMContentLoaded, load

// L'objet event
element.addEventListener("click", (e) => {
    e.preventDefault()    // Empêcher le comportement par défaut
    e.stopPropagation()   // Arrêter la propagation
    console.log(e.target) // Élément cliqué
})

// Délégation d'événements
parent.addEventListener("click", (e) => {
    if (e.target.matches(".btn")) {
        // Gérer le clic sur .btn
    }
})
```

## Async / Await

```javascript
// Promise
const p = new Promise((resolve, reject) => {
    // async operations
    resolve("succès");
    // ou reject(new Error("erreur"))
});

p.then(val => console.log(val))
 .catch(err => console.error(err))
 .finally(() => console.log("terminé"))

// async/await
async function charger() {
    try {
        const res = await fetch("https://api.example.com/data");
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        return data;
    } catch (err) {
        console.error(err);
    }
}

// Parallèle
const [a, b, c] = await Promise.all([fn1(), fn2(), fn3()])
const premier = await Promise.race([fn1(), fn2()])
const tousResultats = await Promise.allSettled([fn1(), fn2()])
```

## Fetch API

```javascript
// GET
const data = await fetch(url).then(r => r.json())

// POST
await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ key: "value" })
})

// Avec gestion d'erreur complète
async function api(url, options = {}) {
    const res = await fetch(url, options);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return res.json();
}
```

## Modules

```javascript
// Exporter
export const PI = 3.14;
export function additionner(a, b) { return a + b; }
export default class MonApp { }

// Importer
import MonApp from "./app.js";
import { PI, additionner } from "./math.js";
import { PI as pi } from "./math.js";
import * as Math2 from "./math.js";

// Import dynamique
const { fn } = await import("./module.js");
```

## localStorage

```javascript
localStorage.setItem("cle", JSON.stringify(valeur))
const val = JSON.parse(localStorage.getItem("cle") ?? "null")
localStorage.removeItem("cle")
localStorage.clear()
```

## Destructuring avancé

```javascript
// Tableau
const [a, b, ...reste] = [1, 2, 3, 4, 5]

// Objet
const { x, y, ...autres } = { x: 1, y: 2, z: 3 }
const { x: monX = 0 } = objet  // renommage + défaut

// Dans les paramètres
function fn([premier, deuxieme]) { ... }
function fn({ nom, age = 25 }) { ... }

// Échange
[a, b] = [b, a]
```

## Spread / Rest

```javascript
// Spread — étaler
const arr2 = [...arr1, 4, 5]
const obj2 = { ...obj1, prop: "val" }
Math.max(...nombres)

// Rest — regrouper
function fn(a, b, ...reste) { }
const { a, ...autresProps } = obj
const [premier, ...autresTours] = tableau
```

## Concepts avancés

```javascript
// Closure
function creerCompteur() {
    let count = 0;
    return () => ++count;  // Accède à count via closure
}

// IIFE (Immediately Invoked Function Expression)
(function() { /* code isolé */ })();
(() => { /* arrow IIFE */ })();

// Nullish assignment
obj.prop ??= "défaut"   // Affecte seulement si null/undefined
obj.prop ||= "défaut"   // Affecte si falsy
obj.prop &&= "nouveau"  // Affecte seulement si truthy
```

---

## 🔗 Liens de référence rapide

| Sujet | MDN |
|-------|-----|
| Array | [MDN Array](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array) |
| Object | [MDN Object](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Object) |
| String | [MDN String](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String) |
| Promise | [MDN Promise](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Promise) |
| Fetch | [MDN Fetch](https://developer.mozilla.org/fr/docs/Web/API/Fetch_API) |
| Classes | [MDN Classes](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Classes) |
| DOM | [MDN DOM](https://developer.mozilla.org/fr/docs/Web/API/Document_Object_Model) |
| Événements | [MDN Events](https://developer.mozilla.org/fr/docs/Web/Events) |
