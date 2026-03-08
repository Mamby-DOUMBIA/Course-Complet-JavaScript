# 17 — Écosystème JavaScript

> **Niveau :** Expert  
> **Durée estimée :** 3 heures

---

## Vue d'ensemble

L'écosystème JavaScript est immense. Cette section présente les outils et frameworks les plus importants que tout développeur JavaScript doit connaître.

```
ÉCOSYSTÈME JAVASCRIPT
│
├── Gestion de packages
│   ├── npm (Node Package Manager) — [npmjs.com](https://www.npmjs.com/)
│   ├── yarn — [yarnpkg.com](https://yarnpkg.com/)
│   └── pnpm — [pnpm.io](https://pnpm.io/)
│
├── Bundlers / Build tools
│   ├── Vite — [vitejs.dev](https://vitejs.dev/)
│   ├── Webpack — [webpack.js.org](https://webpack.js.org/)
│   ├── Rollup — [rollupjs.org](https://rollupjs.org/)
│   └── esbuild — [esbuild.github.io](https://esbuild.github.io/)
│
├── Frameworks front-end
│   ├── React — [react.dev](https://react.dev/)
│   ├── Vue — [vuejs.org](https://vuejs.org/)
│   └── Angular — [angular.dev](https://angular.dev/)
│
├── Méta-frameworks (full-stack)
│   ├── Next.js (React) — [nextjs.org](https://nextjs.org/)
│   ├── Nuxt (Vue) — [nuxt.com](https://nuxt.com/)
│   └── SvelteKit — [kit.svelte.dev](https://kit.svelte.dev/)
│
├── Back-end
│   ├── Express — [expressjs.com](https://expressjs.com/)
│   ├── Fastify — [fastify.io](https://fastify.io/)
│   └── NestJS — [nestjs.com](https://nestjs.com/)
│
├── Tests
│   ├── Jest — [jestjs.io](https://jestjs.io/)
│   ├── Vitest — [vitest.dev](https://vitest.dev/)
│   └── Playwright — [playwright.dev](https://playwright.dev/)
│
└── TypeScript — [typescriptlang.org](https://www.typescriptlang.org/)
```

---

## 1. npm — Gestionnaire de packages

```bash
# Initialiser un projet
npm init -y

# Installer des dépendances
npm install express lodash axios
npm install --save-dev jest eslint prettier nodemon

# Scripts dans package.json
# "scripts": {
#   "start": "node index.js",
#   "dev": "nodemon index.js",
#   "test": "jest",
#   "lint": "eslint src/",
#   "format": "prettier --write src/"
# }
npm run dev
npm test

# Gestion des versions
npm update           # Mettre à jour les dépendances
npm audit            # Vérifier les vulnérabilités
npm audit fix        # Corriger automatiquement
npm outdated         # Voir les packages obsolètes

# Créer et publier un package
npm login
npm publish

# Package.json complet
```

```json
{
  "name": "mon-projet",
  "version": "1.0.0",
  "description": "Un projet JavaScript moderne",
  "main": "src/index.js",
  "type": "module",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js",
    "build": "vite build",
    "test": "jest --coverage",
    "test:watch": "jest --watch",
    "lint": "eslint src/ --ext .js,.jsx",
    "format": "prettier --write src/"
  },
  "dependencies": {
    "express": "^4.18.2",
    "axios": "^1.6.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0",
    "jest": "^29.0.0",
    "eslint": "^8.50.0",
    "prettier": "^3.0.0"
  },
  "engines": {
    "node": ">=18.0.0"
  },
  "license": "MIT"
}
```

---

## 2. React — Bibliothèque UI

React est la bibliothèque la plus populaire pour créer des interfaces utilisateur réactives.

**Concepts fondamentaux :**

```jsx
// Installation
// npm create vite@latest mon-app -- --template react
// cd mon-app && npm install && npm run dev

import { useState, useEffect, useCallback, useMemo } from "react";

// ── Composant fonctionnel de base ─────────────────
function Bonjour({ prenom, age = 0 }) {
    return (
        <div className="salutation">
            <h1>Bonjour, {prenom} !</h1>
            {age > 0 && <p>Vous avez {age} ans.</p>}
        </div>
    );
}

// ── useState — état local ─────────────────────────
function Compteur() {
    const [count, setCount] = useState(0);
    const [message, setMessage] = useState("");

    const incrementer = () => setCount(c => c + 1);
    const decrementer = () => setCount(c => Math.max(0, c - 1));
    const reinitialiser = () => { setCount(0); setMessage("Réinitialisé !"); };

    return (
        <div>
            <p>Compteur : <strong>{count}</strong></p>
            {message && <p className="message">{message}</p>}
            <button onClick={incrementer}>+</button>
            <button onClick={decrementer} disabled={count === 0}>-</button>
            <button onClick={reinitialiser}>Réinitialiser</button>
        </div>
    );
}

// ── useEffect — effets de bord ────────────────────
function ListeUtilisateurs() {
    const [utilisateurs, setUtilisateurs] = useState([]);
    const [chargement, setChargement] = useState(true);
    const [erreur, setErreur] = useState(null);

    useEffect(() => {
        // S'exécute après chaque rendu (par défaut)
        let annule = false; // Éviter les mises à jour après démontage

        async function charger() {
            try {
                setChargement(true);
                const r = await fetch("https://jsonplaceholder.typicode.com/users");
                const data = await r.json();
                if (!annule) setUtilisateurs(data);
            } catch (e) {
                if (!annule) setErreur(e.message);
            } finally {
                if (!annule) setChargement(false);
            }
        }

        charger();

        return () => { annule = true; }; // Nettoyage
    }, []); // [] = exécuter seulement au montage

    if (chargement) return <p>Chargement...</p>;
    if (erreur) return <p>Erreur : {erreur}</p>;

    return (
        <ul>
            {utilisateurs.slice(0, 5).map(u => (
                <li key={u.id}>
                    <strong>{u.name}</strong> — {u.email}
                </li>
            ))}
        </ul>
    );
}

// ── Composant de formulaire contrôlé ─────────────
function FormulaireContact() {
    const [form, setForm] = useState({ nom: "", email: "", message: "" });
    const [soumis, setSoumis] = useState(false);

    const handleChange = (e) => {
        const { name, value } = e.target;
        setForm(prev => ({ ...prev, [name]: value }));
    };

    const handleSubmit = (e) => {
        e.preventDefault();
        console.log("Formulaire :", form);
        setSoumis(true);
        setForm({ nom: "", email: "", message: "" });
    };

    if (soumis) return <p>✅ Message envoyé ! Merci, {form.nom}.</p>;

    return (
        <form onSubmit={handleSubmit}>
            <input name="nom" value={form.nom} onChange={handleChange} placeholder="Votre nom" required />
            <input name="email" value={form.email} onChange={handleChange} type="email" placeholder="Email" required />
            <textarea name="message" value={form.message} onChange={handleChange} placeholder="Votre message" rows="4" required />
            <button type="submit">Envoyer</button>
        </form>
    );
}

// ── App principale ────────────────────────────────
function App() {
    return (
        <div className="app">
            <Bonjour prenom="Alice" age={28} />
            <Compteur />
            <ListeUtilisateurs />
            <FormulaireContact />
        </div>
    );
}

export default App;
```

---

## 3. Vue.js — Framework progressif

Vue est apprécié pour sa courbe d'apprentissage douce et sa flexibilité.

```html
<!-- Installation simple avec CDN (pour tester) -->
<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>

<div id="app">
    <h1>{{ titre }}</h1>
    <p>Compteur : {{ count }}</p>
    <button @click="incrementer">+</button>
    <button @click="decrementer">-</button>

    <input v-model="recherche" placeholder="Chercher un utilisateur...">
    <ul>
        <li v-for="user in utilisateursFiltres" :key="user.id">
            {{ user.name }} — {{ user.email }}
        </li>
        <li v-if="utilisateursFiltres.length === 0">Aucun résultat</li>
    </ul>
</div>

<script>
const { createApp, ref, computed, onMounted } = Vue;

createApp({
    setup() {
        // État réactif
        const titre = ref("Mon App Vue 3");
        const count = ref(0);
        const recherche = ref("");
        const utilisateurs = ref([]);

        // Propriétés calculées
        const utilisateursFiltres = computed(() => {
            if (!recherche.value) return utilisateurs.value;
            const terme = recherche.value.toLowerCase();
            return utilisateurs.value.filter(u =>
                u.name.toLowerCase().includes(terme) ||
                u.email.toLowerCase().includes(terme)
            );
        });

        // Méthodes
        const incrementer = () => count.value++;
        const decrementer = () => count.value = Math.max(0, count.value - 1);

        // Lifecycle hook
        onMounted(async () => {
            const r = await fetch("https://jsonplaceholder.typicode.com/users");
            utilisateurs.value = await r.json();
        });

        return { titre, count, recherche, utilisateurs, utilisateursFiltres, incrementer, decrementer };
    }
}).mount("#app");
</script>
```

---

## 4. Angular — Framework complet

Angular est un framework opinionné et complet, très utilisé en entreprise.

```typescript
// Angular utilise TypeScript par défaut
// Installation : npm install -g @angular/cli
// Créer un projet : ng new mon-projet

// app.component.ts
import { Component, OnInit } from "@angular/core";
import { HttpClient } from "@angular/common/http";

interface Utilisateur {
    id: number;
    name: string;
    email: string;
}

@Component({
    selector: "app-root",
    template: `
        <div class="app">
            <h1>{{ titre }}</h1>
            <p>Compteur : {{ count }}</p>
            <button (click)="incrementer()">+</button>

            <input [(ngModel)]="recherche" placeholder="Rechercher...">

            <ul>
                <li *ngFor="let user of utilisateursFiltres">
                    {{ user.name }} — {{ user.email }}
                </li>
            </ul>
        </div>
    `
})
export class AppComponent implements OnInit {
    titre = "Mon App Angular";
    count = 0;
    recherche = "";
    utilisateurs: Utilisateur[] = [];

    get utilisateursFiltres() {
        return this.utilisateurs.filter(u =>
            u.name.toLowerCase().includes(this.recherche.toLowerCase())
        );
    }

    constructor(private http: HttpClient) {}

    ngOnInit() {
        this.http.get<Utilisateur[]>("https://jsonplaceholder.typicode.com/users")
            .subscribe(users => this.utilisateurs = users);
    }

    incrementer() { this.count++; }
}
```

---

## 5. TypeScript — JavaScript typé

TypeScript ajoute des **types statiques** à JavaScript, ce qui permet de détecter les erreurs avant l'exécution.

```typescript
// Installation : npm install typescript --save-dev
// Compiler : npx tsc fichier.ts
// Config : npx tsc --init (crée tsconfig.json)

// ── Types de base ─────────────────────────────────
let prenom: string = "Alice";
let age: number = 28;
let estActif: boolean = true;
let valeur: null = null;

// Tableau typé
let nombres: number[] = [1, 2, 3, 4, 5];
let prenoms: Array<string> = ["Alice", "Bob"];

// Tuple (tableau de types mixtes fixes)
let coordonnee: [number, number] = [48.8566, 2.3522];
let triplet: [string, number, boolean] = ["Alice", 28, true];

// ── Interfaces ────────────────────────────────────
interface Utilisateur {
    id: number;
    nom: string;
    email: string;
    role?: "admin" | "user" | "moderateur"; // ? = optionnel
    readonly creeA: Date; // readonly = non modifiable après création
}

function afficherUtilisateur(user: Utilisateur): string {
    return `${user.nom} (${user.email})`;
}

const alice: Utilisateur = {
    id: 1,
    nom: "Alice",
    email: "alice@example.com",
    role: "admin",
    creeA: new Date()
};

// ── Types génériques ──────────────────────────────
function premier<T>(tableau: T[]): T | undefined {
    return tableau[0];
}

const premierNombre = premier([1, 2, 3]);    // type: number | undefined
const premierMot = premier(["a", "b"]);      // type: string | undefined

// Réponse API générique
interface ApiReponse<T> {
    succes: boolean;
    donnees: T;
    message?: string;
}

async function fetchTyped<T>(url: string): Promise<ApiReponse<T>> {
    const r = await fetch(url);
    return r.json() as Promise<ApiReponse<T>>;
}

// ── Classes TypeScript ────────────────────────────
class Service<T extends { id: number }> {
    private elements: T[] = [];

    ajouter(element: T): void {
        this.elements.push(element);
    }

    trouver(id: number): T | undefined {
        return this.elements.find(e => e.id === id);
    }

    lister(): T[] {
        return [...this.elements];
    }
}

const serviceUsers = new Service<Utilisateur>();
serviceUsers.ajouter(alice);
const trouve = serviceUsers.trouver(1); // type: Utilisateur | undefined
```

---

## 📚 Ressources officielles

| Outil | Documentation | Guide débutant |
|-------|--------------|----------------|
| npm | [docs.npmjs.com](https://docs.npmjs.com/) | [npmjs.com/get-npm](https://www.npmjs.com/get-npm) |
| React | [react.dev](https://react.dev/) | [react.dev/learn](https://react.dev/learn) |
| Vue | [vuejs.org](https://vuejs.org/) | [vuejs.org/tutorial](https://vuejs.org/tutorial/) |
| Angular | [angular.dev](https://angular.dev/) | [angular.dev/tutorials](https://angular.dev/tutorials) |
| TypeScript | [typescriptlang.org](https://www.typescriptlang.org/) | [typescriptlang.org/docs](https://www.typescriptlang.org/docs/) |
| Vite | [vitejs.dev](https://vitejs.dev/) | [vitejs.dev/guide](https://vitejs.dev/guide/) |

---

**Suite du cours :** [18 — Projets Pratiques →](../18-projects/README.md)
