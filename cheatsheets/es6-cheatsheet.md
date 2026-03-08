# 📋 Mémo ES6+ (ECMAScript 2015 et suivants)

## ES2015 (ES6) — La révolution

```javascript
// let / const
let x = 1;      const PI = 3.14;

// Arrow functions
const fn = (a, b) => a + b;

// Template literals
`Bonjour ${nom} !`

// Destructuring
const [a, b] = [1, 2];
const { x, y } = { x: 1, y: 2 };

// Spread / Rest
const arr2 = [...arr1, 4, 5];
function fn(...args) { }

// Paramètres par défaut
function greet(name = "World") { }

// Classes
class Animal { constructor(nom) { this.nom = nom; } }
class Chien extends Animal { }

// Modules
export default function fn() { }
import fn from "./module.js";

// Promises
new Promise((resolve, reject) => { });

// Symbol
const id = Symbol("id");

// Iterators / Generators
function* gen() { yield 1; yield 2; }
for (const val of gen()) { }

// Map / Set
const map = new Map([["a", 1]]);
const set = new Set([1, 2, 3]);

// WeakMap / WeakSet (références faibles)
const wm = new WeakMap();
```

## ES2017 — async/await

```javascript
async function fn() {
    const data = await fetchData();
}

// Object.values / Object.entries
Object.values({ a: 1, b: 2 })   // [1, 2]
Object.entries({ a: 1 })         // [["a", 1]]

// String.padStart / padEnd
"5".padStart(3, "0")  // "005"
```

## ES2019

```javascript
arr.flat()              // Aplatir 1 niveau
arr.flat(Infinity)      // Aplatir tous niveaux
arr.flatMap(fn)         // map + flat(1)
Object.fromEntries([["a", 1]])   // {a: 1}
str.trimStart()  str.trimEnd()   // Supprimer espaces
```

## ES2020

```javascript
// Optional chaining
obj?.prop?.sous          // undefined si obj null

// Nullish coalescing
val ?? "défaut"          // "défaut" si null/undefined

// BigInt
const grand = 9007199254740992n;

// Promise.allSettled
await Promise.allSettled([p1, p2, p3])

// globalThis (universel)
globalThis.setTimeout(() => {}, 0)

// String.matchAll
for (const match of str.matchAll(/pattern/g)) { }
```

## ES2021

```javascript
str.replaceAll("a", "b")     // Remplacer toutes occurrences
Promise.any([p1, p2, p3])    // Premier succès
num.toLocaleString()         // Formatage localisé
x &&= newVal                 // x = x && newVal
x ||= newVal                 // x = x || newVal
x ??= newVal                 // x = x ?? newVal
```

## ES2022

```javascript
// Champs privés de classe
class Cls { #private = 0; }

// await au niveau du module (top-level await)
const data = await fetch(url).then(r => r.json());

// Array.at()
arr.at(-1)   // Dernier élément
arr.at(-2)   // Avant-dernier

// Object.hasOwn (remplace hasOwnProperty)
Object.hasOwn(obj, "prop")

// structuredClone (deep copy)
const copie = structuredClone(original);

// Error.cause
throw new Error("Message", { cause: originalError });
```

## ES2023

```javascript
arr.findLast(fn)      // Dernier élément correspondant
arr.findLastIndex(fn) // Index du dernier correspondant
arr.toSorted(fn)      // Trier sans modifier l'original
arr.toReversed()      // Inverser sans modifier l'original
arr.toSpliced(i, n)   // splice sans modifier l'original
arr.with(i, val)      // Modifier index sans muter
```

## ES2024

```javascript
Object.groupBy(arr, fn)   // Grouper un tableau
Map.groupBy(arr, fn)      // Grouper dans une Map
Promise.withResolvers()   // resolve/reject exposés
Atomics.waitAsync()       // Attente asynchrone shared memory
```
