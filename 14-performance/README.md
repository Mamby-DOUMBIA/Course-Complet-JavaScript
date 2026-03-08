# 14 — Performance et Optimisation

> **Niveau :** Avancé  
> **Durée estimée :** 2 heures

---

## 1. Optimisation du code JavaScript

```javascript
// ══════════════════════════════════════════════════
// Mémoïsation — Éviter les calculs répétitifs
// ══════════════════════════════════════════════════

function memoiser(fn) {
    const cache = new Map();
    return function(...args) {
        const cle = JSON.stringify(args);
        if (cache.has(cle)) return cache.get(cle);
        const resultat = fn.apply(this, args);
        cache.set(cle, resultat);
        return resultat;
    };
}

// Fibonacci sans mémoïsation : O(2^n) — exponentiellement lent
function fibLent(n) {
    if (n <= 1) return n;
    return fibLent(n - 1) + fibLent(n - 2);
}

// Fibonacci avec mémoïsation : O(n) — linéaire
const fibRapide = memoiser(function fib(n) {
    if (n <= 1) return n;
    return fibRapide(n - 1) + fibRapide(n - 2);
});

console.time("Lent (n=35)");
console.log(fibLent(35));   // 9227465 — plusieurs secondes !
console.timeEnd("Lent (n=35)");

console.time("Rapide (n=35)");
console.log(fibRapide(35)); // 9227465 — instantané !
console.timeEnd("Rapide (n=35)");

// ══════════════════════════════════════════════════
// Debounce et Throttle — Limiter les appels fréquents
// ══════════════════════════════════════════════════

// Debounce : attendre que les appels s'arrêtent
function debounce(fn, delai) {
    let timer;
    return function(...args) {
        clearTimeout(timer);
        timer = setTimeout(() => fn.apply(this, args), delai);
    };
}

// Throttle : limiter la fréquence d'exécution
function throttle(fn, limite) {
    let last = 0;
    return function(...args) {
        const now = Date.now();
        if (now - last >= limite) {
            last = now;
            return fn.apply(this, args);
        }
    };
}

// Utilisation
const rechercheDebounced = debounce(terme => {
    console.log(`Recherche : "${terme}"`);
    // fetch(`/api/recherche?q=${terme}`)...
}, 400);

const scrollThrottled = throttle(() => {
    const y = window.scrollY;
    console.log(`Scroll : ${y}px`);
}, 100);

document.querySelector("#recherche")?.addEventListener("input", e => rechercheDebounced(e.target.value));
window.addEventListener("scroll", scrollThrottled);

// ══════════════════════════════════════════════════
// DOM Batching — Grouper les modifications DOM
// ══════════════════════════════════════════════════

// ❌ Mauvais : force le recalcul du layout à chaque itération
function afficherElementsMauvais(items) {
    const liste = document.querySelector("#liste");
    items.forEach(item => {
        const li = document.createElement("li");
        li.textContent = item;
        liste.appendChild(li); // Modification DOM à chaque itération !
    });
}

// ✅ Bon : une seule modification DOM
function afficherElementsBon(items) {
    const fragment = document.createDocumentFragment();
    items.forEach(item => {
        const li = document.createElement("li");
        li.textContent = item;
        fragment.appendChild(li); // En mémoire seulement
    });
    document.querySelector("#liste").appendChild(fragment); // 1 seule opération DOM !
}

// ✅ Encore plus rapide : innerHTML (mais perd les event listeners)
function afficherElementsInnerHTML(items) {
    document.querySelector("#liste").innerHTML = items.map(i => `<li>${i}</li>`).join("");
}

// ══════════════════════════════════════════════════
// requestAnimationFrame — Animations performantes
// ══════════════════════════════════════════════════

// ❌ Mauvais : setTimeout n'est pas synchronisé avec le refresh de l'écran
function animer() {
    const el = document.querySelector(".boite");
    let x = 0;
    setInterval(() => {
        x += 2;
        el.style.transform = `translateX(${x}px)`;
    }, 16); // ~60fps mais pas garanti
}

// ✅ Bon : requestAnimationFrame est synchronisé avec l'écran
function animerRAF() {
    const el = document.querySelector(".boite");
    let x = 0;

    function frame() {
        x += 2;
        el.style.transform = `translateX(${x}px)`;

        if (x < 400) {
            requestAnimationFrame(frame); // Prochain rendu
        }
    }

    requestAnimationFrame(frame);
}

// Animation avec contrôle (start/stop/reset)
function creerAnimation(element, distance = 300, vitesse = 3) {
    let x = 0;
    let animId = null;
    let en_cours = false;

    function frame() {
        if (!en_cours) return;
        x = Math.min(x + vitesse, distance);
        element.style.transform = `translateX(${x}px)`;
        if (x < distance) animId = requestAnimationFrame(frame);
        else console.log("Animation terminée !");
    }

    return {
        start() { en_cours = true; animId = requestAnimationFrame(frame); },
        stop() { en_cours = false; cancelAnimationFrame(animId); },
        reset() { this.stop(); x = 0; element.style.transform = ""; }
    };
}
```

---

## 2. Gestion de la mémoire

```javascript
// ══════════════════════════════════════════════════
// Fuites mémoire — à éviter
// ══════════════════════════════════════════════════

// ❌ Fuite : event listener non supprimé
class Composant {
    constructor() {
        this.onClick = this.handleClick.bind(this);
        document.addEventListener("click", this.onClick); // Retenu en mémoire !
    }

    handleClick() { console.log("Clic !"); }

    // ❌ Oublié : pas de nettoyage
    destroy() { }
}

// ✅ Correct : supprimer les listeners à la destruction
class ComposantPropre {
    constructor(element) {
        this.element = element;
        this.onClick = this.handleClick.bind(this);
        this.element.addEventListener("click", this.onClick);
    }

    handleClick() { console.log("Clic !"); }

    destroy() {
        this.element.removeEventListener("click", this.onClick);
        this.element = null;
        console.log("✅ Nettoyage effectué");
    }
}

// WeakMap et WeakSet — références faibles (n'empêchent pas le GC)
const metadonnees = new WeakMap();

function associerMetadonnees(objet, meta) {
    metadonnees.set(objet, meta); // Si objet est collecté par GC, la clé disparaît aussi
}

let monObjet = { nom: "Alice" };
associerMetadonnees(monObjet, { cree: new Date(), auteur: "System" });

console.log(metadonnees.get(monObjet)); // { cree: ..., auteur: "System" }

monObjet = null; // L'objet peut être collecté par le GC
// La clé dans metadonnees est automatiquement supprimée (pas de fuite !)

// ══════════════════════════════════════════════════
// Mesurer les performances
// ══════════════════════════════════════════════════

// console.time / timeEnd
console.time("mon-operation");
let sum = 0;
for (let i = 0; i < 1_000_000; i++) sum += i;
console.timeEnd("mon-operation"); // Affiche la durée

// performance.now() — plus précis
const debut = performance.now();
const tableau = Array.from({ length: 100_000 }, (_, i) => i).filter(n => n % 2 === 0);
const fin = performance.now();
console.log(`Durée : ${(fin - debut).toFixed(4)}ms`);
console.log(`${tableau.length} nombres pairs`);

// Profiler du code
function mesurer(nom, fn, repetitions = 1000) {
    const debut = performance.now();
    for (let i = 0; i < repetitions; i++) fn();
    const fin = performance.now();
    return {
        nom,
        total: `${(fin - debut).toFixed(2)}ms`,
        moyenne: `${((fin - debut) / repetitions).toFixed(4)}ms`,
        repetitions
    };
}

const resultForOf = mesurer("for...of", () => {
    let s = 0;
    for (const n of [1, 2, 3, 4, 5]) s += n;
});

const resultForClassique = mesurer("for classique", () => {
    let s = 0;
    const arr = [1, 2, 3, 4, 5];
    for (let i = 0; i < arr.length; i++) s += arr[i];
});

console.table([resultForOf, resultForClassique]);
```

---

## 3. Bonnes pratiques de performance

```javascript
// ✅ 1. Cacher les longueurs des tableaux
const grand = new Array(100000).fill(0);

// ❌ Légèrement moins efficace (recalcule .length à chaque tour)
for (let i = 0; i < grand.length; i++) { /* ... */ }

// ✅ Légèrement plus efficace (longueur calculée une seule fois)
for (let i = 0, len = grand.length; i < len; i++) { /* ... */ }

// ✅ 2. Éviter les conversions de type implicites
const nombre = "42";
// ❌ Conversion implicite dans la comparaison
if (nombre == 42) { /* ... */ }
// ✅ Comparaison stricte
if (parseInt(nombre, 10) === 42) { /* ... */ }
if (+nombre === 42) { /* ... */ }

// ✅ 3. Utiliser les méthodes array modernes avec parcimonie
const grands = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Chaîne de méthodes : 3 passes sur le tableau
const r1 = grands
    .filter(n => n > 3)
    .map(n => n * 2)
    .reduce((a, b) => a + b, 0);

// Version optimisée : 1 seule passe
const r2 = grands.reduce((acc, n) => n > 3 ? acc + n * 2 : acc, 0);

// ✅ 4. Lazy evaluation
function* nombresParesseux(tableau) {
    for (const n of tableau) {
        if (n > 3) yield n * 2;
    }
}
const gen = nombresParesseux(grands);
console.log(gen.next().value); // 8 — seulement le premier calculé !

// ✅ 5. Web Workers pour les calculs lourds
// workers/calcul.js
// self.addEventListener("message", e => {
//     const { tableau } = e.data;
//     const resultat = tableau.reduce((a, b) => a + b, 0);
//     self.postMessage({ resultat });
// });

// main.js
function calculerAvecWorker(tableau) {
    return new Promise((resolve, reject) => {
        const worker = new Worker("workers/calcul.js");
        worker.postMessage({ tableau });
        worker.addEventListener("message", e => {
            resolve(e.data.resultat);
            worker.terminate();
        });
        worker.addEventListener("error", reject);
    });
}
```

---

## 📚 Ressources

- [MDN — Performance](https://developer.mozilla.org/fr/docs/Web/Performance)
- [MDN — Memory Management](https://developer.mozilla.org/fr/docs/Web/JavaScript/Memory_management)
- [MDN — requestAnimationFrame](https://developer.mozilla.org/fr/docs/Web/API/window/requestAnimationFrame)
- [web.dev — Performance](https://web.dev/performance/)

---

**Suite du cours :** [15 — Sécurité Web →](../15-security/README.md)
