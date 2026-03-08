# 12 — Modules JavaScript (ES Modules)

> **Niveau :** Avancé  
> **Durée estimée :** 2 heures  
> **Prérequis :** Sections 05, 06

---

## 1. Pourquoi les modules ?

Sans modules, tout le code JavaScript partage le même espace de noms global. Cela provoque des collisions de noms et rend le code difficile à maintenir.

Les **modules ES** (ES2015+) permettent de :
- **Encapsuler** le code dans des fichiers séparés
- **Exporter** uniquement ce qui doit être accessible
- **Importer** uniquement ce dont on a besoin
- Éviter la pollution du scope global

---

## 2. Export

```javascript
// ── mathUtils.js ──────────────────────────────────

// Export nommé : exporter plusieurs éléments
export const PI = 3.14159265358979;
export const E  = 2.71828182845905;

export function additionner(a, b) { return a + b; }
export function soustraire(a, b) { return a - b; }
export function multiplier(a, b) { return a * b; }
export function diviser(a, b) {
    if (b === 0) throw new Error("Division par zéro !");
    return a / b;
}

export class Calculatrice {
    constructor() { this.historique = []; }

    calculer(a, op, b) {
        let resultat;
        switch(op) {
            case "+": resultat = a + b; break;
            case "-": resultat = a - b; break;
            case "*": resultat = a * b; break;
            case "/": resultat = diviser(a, b); break;
            default: throw new Error(`Opérateur inconnu : ${op}`);
        }
        this.historique.push(`${a} ${op} ${b} = ${resultat}`);
        return resultat;
    }

    afficherHistorique() {
        this.historique.forEach((h, i) => console.log(`${i + 1}. ${h}`));
    }
}

// Export groupé en fin de fichier
const CONSTANTES = { PI, E, GOLDEN_RATIO: 1.61803 };
export { CONSTANTES };

// ── userService.js ────────────────────────────────
// Export par défaut : un seul par fichier
export default class UserService {
    constructor(apiUrl) {
        this.apiUrl = apiUrl;
        this.cache = new Map();
    }

    async getUser(id) {
        if (this.cache.has(id)) return this.cache.get(id);
        const r = await fetch(`${this.apiUrl}/users/${id}`);
        const user = await r.json();
        this.cache.set(id, user);
        return user;
    }

    async getUsers() {
        const r = await fetch(`${this.apiUrl}/users`);
        return r.json();
    }
}
```

## 3. Import

```javascript
// ── main.js ───────────────────────────────────────

// Import nommé : noms exacts des exports
import { additionner, soustraire, PI } from "./mathUtils.js";

console.log(additionner(5, 3)); // 8
console.log(PI);                // 3.14159...

// Renommer lors de l'import
import { multiplier as mult, diviser as div } from "./mathUtils.js";
console.log(mult(4, 5)); // 20

// Importer tout dans un namespace
import * as Math2 from "./mathUtils.js";
console.log(Math2.PI);               // 3.14159...
console.log(Math2.additionner(2, 3)); // 5
const calc = new Math2.Calculatrice();
calc.calculer(10, "+", 5);

// Import par défaut : nom libre au choix
import UserService from "./userService.js";
const service = new UserService("https://jsonplaceholder.typicode.com");

// Mélanger default et nommés
import UserService2, { additionner as add } from "./userService.js";

// Import dynamique (lazy loading) — retourne une Promise
async function chargerModule() {
    const { default: GraphModule } = await import("./graph.js");
    const graph = new GraphModule();
    graph.render();
}

// Utile pour charger des modules conditionnellement
const bouton = document.querySelector("#charger-graphique");
bouton.addEventListener("click", chargerModule);
```

## 4. Organisation d'un projet modulaire

```
src/
├── index.js              # Point d'entrée principal
├── config.js             # Configuration globale
├── services/
│   ├── api.js            # Service API centralisé
│   ├── auth.js           # Authentification
│   └── storage.js        # Stockage local
├── utils/
│   ├── dom.js            # Helpers DOM
│   ├── format.js         # Formatage (dates, nombres...)
│   └── validation.js     # Validation de formulaires
├── components/
│   ├── navbar.js         # Composant barre de navigation
│   ├── modal.js          # Composant modale
│   └── table.js          # Composant tableau
└── pages/
    ├── home.js           # Page d'accueil
    └── profile.js        # Page profil
```

```javascript
// config.js
export const CONFIG = Object.freeze({
    API_URL: "https://api.example.com",
    VERSION: "1.0.0",
    ITEMS_PAR_PAGE: 20,
    LANGUES_SUPPORTEES: ["fr", "en", "es"]
});

// utils/format.js
export const formaterDate = (date, locale = "fr-FR") =>
    new Date(date).toLocaleDateString(locale, { day: "numeric", month: "long", year: "numeric" });

export const formaterPrix = (montant, devise = "EUR") =>
    new Intl.NumberFormat("fr-FR", { style: "currency", currency: devise }).format(montant);

export const formaterNombre = (n) =>
    new Intl.NumberFormat("fr-FR").format(n);

// utils/validation.js
export const valider = {
    email: v => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v),
    telephone: v => /^(\+33|0)[1-9](\d{2}){4}$/.test(v.replace(/\s/g, "")),
    codePostal: v => /^\d{5}$/.test(v),
    url: v => { try { new URL(v); return true; } catch { return false; } }
};

// services/api.js
import { CONFIG } from "../config.js";

export class ApiService {
    static async get(chemin) {
        const r = await fetch(`${CONFIG.API_URL}${chemin}`);
        if (!r.ok) throw new Error(`HTTP ${r.status}`);
        return r.json();
    }

    static async post(chemin, data) {
        const r = await fetch(`${CONFIG.API_URL}${chemin}`, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(data)
        });
        if (!r.ok) throw new Error(`HTTP ${r.status}`);
        return r.json();
    }
}

// index.js — Point d'entrée
import { CONFIG } from "./config.js";
import { formaterDate, formaterPrix } from "./utils/format.js";
import { valider } from "./utils/validation.js";
import { ApiService } from "./services/api.js";

console.log(`App v${CONFIG.VERSION} démarrée`);
```

## 5. Dans le navigateur

```html
<!-- Dans le HTML : type="module" est obligatoire -->
<script type="module" src="index.js"></script>

<!-- Avantages automatiques avec type="module" :
     - Strict mode activé par défaut
     - Scope isolé (pas de pollution globale)
     - Chargement différé (comme defer)
     - Support de import/export natif -->
```

---

## 📚 Ressources

- [MDN — Modules JavaScript](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Modules)
- [JavaScript.info — Modules](https://fr.javascript.info/modules-intro)
- [MDN — import](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Statements/import)
- [MDN — export](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Statements/export)

---

**Suite du cours :** [13 — JavaScript Avancé →](../13-advanced/README.md)

## 2. Syntaxe export / import

```javascript
// ─── fichier: utils/math.js ───────────────────────────────────────────────

// Export nommé — exporter plusieurs éléments
export const PI = 3.14159265358979;
export const E = 2.71828182845905;

export function additionner(a, b) { return a + b; }
export function multiplier(a, b) { return a * b; }

export class Vecteur {
    constructor(x, y) {
        this.x = x;
        this.y = y;
    }
    longueur() {
        return Math.sqrt(this.x ** 2 + this.y ** 2);
    }
}

// ─── fichier: utils/formatters.js ─────────────────────────────────────────

// Export par défaut — un seul par fichier
export default function formaterDevise(montant, devise = "EUR") {
    return new Intl.NumberFormat("fr-FR", {
        style: "currency",
        currency: devise
    }).format(montant);
}

// Mélange export par défaut ET nommés
export const DEVISES = ["EUR", "USD", "GBP"];
```

```javascript
// ─── fichier: main.js ─────────────────────────────────────────────────────

// Import des exports nommés
import { PI, additionner, Vecteur } from "./utils/math.js";

// Import de l'export par défaut
import formaterDevise from "./utils/formatters.js";

// Import mélangé (défaut + nommés)
import formaterDevise, { DEVISES } from "./utils/formatters.js";

// Import avec alias
import { additionner as add, multiplier as mul } from "./utils/math.js";

// Import de tout dans un namespace
import * as Math2 from "./utils/math.js";
console.log(Math2.PI);            // 3.14159...
console.log(Math2.additionner(3, 4)); // 7

// Utilisation
console.log(PI);                          // 3.14159...
console.log(additionner(5, 3));           // 8
console.log(formaterDevise(1299.99));     // "1 299,99 €"

const v = new Vecteur(3, 4);
console.log(v.longueur());               // 5
```

## 3. Dans le HTML

```html
<!-- Type "module" active les ES Modules -->
<script type="module" src="main.js"></script>

<!-- Les modules sont différés (defer) par défaut -->
<!-- Ils ne bloquent pas le parsing HTML -->
```

## 4. Re-export et barrels

```javascript
// ─── utils/index.js (fichier "barrel") ───────────────────────────────────

// Re-exporter depuis plusieurs fichiers en un seul point d'entrée
export { additionner, multiplier, PI } from "./math.js";
export { default as formaterDevise, DEVISES } from "./formatters.js";
export { default as validerEmail } from "./validators.js";

// ─── main.js ─────────────────────────────────────────────────────────────

// Importer depuis un seul endroit
import { additionner, formaterDevise, DEVISES } from "./utils/index.js";
```

## 5. Import dynamique

```javascript
// Charger un module à la demande (lazy loading)
async function chargerModule() {
    // Le module est chargé seulement quand cette fonction est appelée
    const { analyserDonnees } = await import("./analytics.js");
    analyserDonnees();
}

// Utile pour le code splitting
document.getElementById("btnGraphique").addEventListener("click", async () => {
    const { AfficherGraphique } = await import("./modules/graphique.js");
    new AfficherGraphique("#conteneur").render(donnees);
});
```

---

## 📚 Ressources

- [MDN — Modules JavaScript](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Modules)
- [JavaScript.info — Modules](https://fr.javascript.info/modules-intro)
- [Node.js — ESM](https://nodejs.org/api/esm.html)

---

**Suite du cours :** [13 — JavaScript Avancé →](../13-advanced/README.md)
