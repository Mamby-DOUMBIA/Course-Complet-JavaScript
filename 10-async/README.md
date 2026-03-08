# 10 — Programmation Asynchrone

> **Niveau :** Avancé | **Durée :** 5 heures | **Prérequis :** Sections 05, 06

---

## Table des matières

1. [Comprendre l'asynchrone](#1-comprendre-lasynchrone)
2. [Callbacks](#2-callbacks)
3. [Promises](#3-promises)
4. [async / await](#4-async--await)
5. [Gestion des erreurs](#5-gestion-des-erreurs)
6. [Patterns avancés](#6-patterns-avancés)
7. [Exercices pratiques](#7-exercices-pratiques)

---

## 1. Comprendre l'asynchrone

### JavaScript est single-threaded

JavaScript exécute une seule instruction à la fois. Pourtant il gère des opérations longues (requêtes réseau, timers) sans bloquer grâce à la **boucle d'événements (Event Loop)**.

```
┌──────────────────────────────────────────────────────┐
│                MODÈLE D'EXÉCUTION JS                 │
│                                                      │
│  Call Stack        Event Loop       Callback Queue   │
│  ──────────        ──────────       ───────────────  │
│  [main()]    ←──  surveille  ──→  [timer cb]         │
│                                  [fetch cb]          │
│                                  [click cb]          │
│                                                      │
│  Web APIs                                            │
│  ──────────────────────────────────────              │
│  setTimeout ✓  fetch ✓  DOM events ✓  Promises ✓    │
└──────────────────────────────────────────────────────┘
```

### Démonstration de l'ordre d'exécution

```javascript
// Comprendre micro-tâches vs macro-tâches
console.log("1 — Synchrone");

setTimeout(() => console.log("4 — Macro-tâche (setTimeout 0ms)"), 0);

Promise.resolve().then(() => console.log("3 — Micro-tâche (Promise)"));

console.log("2 — Synchrone");

// Ordre : 1 → 2 → 3 → 4
// Les micro-tâches (Promises) passent AVANT les macro-tâches (setTimeout)

// Problème du code bloquant
function attendreBloquant(ms) {
    const debut = Date.now();
    while (Date.now() - debut < ms) { /* bloque tout ! */ }
}

// Solution : ne JAMAIS bloquer, utiliser setTimeout/Promise
function attendre(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

async function demo() {
    console.log("Début");
    await attendre(1000); // Non-bloquant !
    console.log("Après 1 seconde");
}
demo();
```

---

## 2. Callbacks

### Définition et usage

Un **callback** est une fonction passée en argument qui sera appelée plus tard.

```javascript
// Callback synchrone
function appliquer(tableau, transformation) {
    return tableau.map(transformation);
}
console.log(appliquer([1, 2, 3], x => x * 2)); // [2, 4, 6]

// Callback asynchrone avec setTimeout
function chargerApresDelai(donnees, delai, callback) {
    console.log(`Chargement en cours...`);
    setTimeout(() => {
        callback(null, donnees); // Convention Node.js: (erreur, données)
    }, delai);
}

chargerApresDelai({ nom: "Alice" }, 500, (err, data) => {
    if (err) return console.error("Erreur:", err);
    console.log("Reçu:", data);
});

// Simulation complète de requête async
function simulerRequete(url, onSucces, onErreur) {
    console.log(`→ GET ${url}`);
    setTimeout(() => {
        if (Math.random() > 0.3) {
            onSucces({ status: 200, data: { id: 1, nom: "Alice" } });
        } else {
            onErreur(new Error("Réseau indisponible"));
        }
    }, 600);
}

simulerRequete(
    "https://api.example.com/users/1",
    res => console.log("✅", res.data),
    err => console.error("❌", err.message)
);
```

### L'enfer des callbacks

```javascript
// ❌ Pyramide de la mort — difficile à lire et maintenir
function chargerProfilCB(userId, cb) {
    chargerUser(userId, (err, user) => {
        if (err) return cb(err);
        chargerCommandes(user.id, (err2, commandes) => {
            if (err2) return cb(err2);
            chargerDetails(commandes[0].id, (err3, details) => {
                if (err3) return cb(err3);
                envoyerEmail(user.email, (err4, res) => {
                    if (err4) return cb(err4);
                    cb(null, { user, commandes, details, emailEnvoye: res });
                });
            });
        });
    });
}
// → Les Promises et async/await résolvent exactement ce problème
```

---

## 3. Promises

### Anatomie d'une Promise

```javascript
// Créer une Promise
const maPromesse = new Promise((resolve, reject) => {
    //                          ↑ succès   ↑ échec
    
    const operationReussie = true;
    
    if (operationReussie) {
        resolve("Données chargées !");  // → état FULFILLED
    } else {
        reject(new Error("Échec !"));  // → état REJECTED
    }
});

// Consommer
maPromesse
    .then(valeur => {
        console.log("✅", valeur);
        return valeur.toUpperCase(); // Peut transformer et chaîner
    })
    .then(valeurTransformee => {
        console.log("📦", valeurTransformee);
    })
    .catch(err => {
        console.error("❌", err.message);
    })
    .finally(() => {
        console.log("⏹️ Toujours exécuté");
    });
```

### Fonctions retournant des Promises

```javascript
// Bonne pratique : retourner une Promise depuis une fonction
function chargerUtilisateur(id) {
    return new Promise((resolve, reject) => {
        const BD = {
            1: { id: 1, nom: "Alice", email: "alice@ex.com", role: "admin" },
            2: { id: 2, nom: "Bob",   email: "bob@ex.com",   role: "utilisateur" },
            3: { id: 3, nom: "Charlie", email: "charlie@ex.com", role: "moderateur" }
        };
        setTimeout(() => {
            const user = BD[id];
            user ? resolve(user) : reject(new Error(`Utilisateur ${id} introuvable`));
        }, 400);
    });
}

function chargerPermissions(role) {
    return new Promise(resolve => {
        const PERMS = {
            admin:       ["lire", "ecrire", "supprimer", "gerer"],
            moderateur:  ["lire", "ecrire", "supprimer"],
            utilisateur: ["lire", "ecrire"]
        };
        setTimeout(() => resolve(PERMS[role] || ["lire"]), 200);
    });
}

function attendre(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

// Chaîner les Promises — beaucoup plus lisible que les callbacks !
chargerUtilisateur(1)
    .then(user => {
        console.log(`👤 ${user.nom}`);
        return chargerPermissions(user.role); // Retourner une Promise
    })
    .then(perms => {
        console.log(`🔑 ${perms.join(", ")}`);
    })
    .catch(err => console.error("💥", err.message));
```

### Promise.all, Promise.race et Promise.allSettled

```javascript
// Promise.all : toutes en parallèle, échoue si une échoue
console.time("parallèle");
Promise.all([
    chargerUtilisateur(1),
    chargerUtilisateur(2),
    chargerUtilisateur(3)
])
.then(([u1, u2, u3]) => {
    console.timeEnd("parallèle"); // ~400ms au lieu de 1200ms en série
    console.log("Tous chargés:", u1.nom, u2.nom, u3.nom);
})
.catch(err => console.error("Au moins un a échoué:", err.message));

// Promise.allSettled : toutes, succès ou échec, sans exception
Promise.allSettled([
    chargerUtilisateur(1),
    chargerUtilisateur(999), // Va échouer
    chargerUtilisateur(2)
]).then(resultats => {
    resultats.forEach((r, i) => {
        if (r.status === "fulfilled") {
            console.log(`✅ [${i}] ${r.value.nom}`);
        } else {
            console.log(`❌ [${i}] ${r.reason.message}`);
        }
    });
});

// Promise.race : la première qui se résout gagne
Promise.race([
    new Promise(r => setTimeout(() => r("Lente 2s"), 2000)),
    new Promise(r => setTimeout(() => r("Rapide 0.5s"), 500)),
    new Promise(r => setTimeout(() => r("Moyenne 1s"), 1000))
]).then(gagnant => console.log("Gagnant:", gagnant)); // "Rapide 0.5s"

// Promise.any : la première à RÉUSSIR (ES2021)
Promise.any([
    Promise.reject(new Error("Échec 1")),
    new Promise(r => setTimeout(() => r("Succès !"), 500)),
    Promise.reject(new Error("Échec 2"))
]).then(v => console.log("Premier succès:", v)); // "Succès !"

// Promise utilitaire avec timeout
function avecTimeout(promise, ms) {
    const timeout = new Promise((_, reject) =>
        setTimeout(() => reject(new Error(`Timeout après ${ms}ms`)), ms)
    );
    return Promise.race([promise, timeout]);
}

avecTimeout(chargerUtilisateur(1), 200) // 200ms < 400ms → timeout !
    .then(u => console.log(u.nom))
    .catch(err => console.error("Timeout:", err.message));
```

---

## 4. async / await

### Syntaxe de base

```javascript
// async : marque une fonction comme asynchrone (retourne toujours une Promise)
// await : suspend l'exécution jusqu'à résolution de la Promise

async function chargerProfil(userId) {
    // await "déplie" la Promise → donne la valeur directement
    const user = await chargerUtilisateur(userId);
    console.log(`Utilisateur : ${user.nom}`);
    
    const perms = await chargerPermissions(user.role);
    console.log(`Permissions : ${perms.join(", ")}`);
    
    // Retourner un objet assemblé (automatiquement emballé dans une Promise)
    return { user, perms };
}

// Appeler une fonction async
chargerProfil(1).then(p => console.log("Profil :", p));

// Ou avec await dans un autre contexte async
async function main() {
    const profil = await chargerProfil(1);
    console.log("Prêt :", profil.user.nom);
}
main();

// ─── Comparaison .then() vs async/await ───────────────────

// Version .then() — fonctionne mais moins lisible
function chargerAvecThen(id) {
    return chargerUtilisateur(id)
        .then(user => chargerPermissions(user.role)
            .then(perms => ({ user, perms }))
        );
}

// Version async/await — lisible comme du code synchrone
async function chargerAvecAwait(id) {
    const user  = await chargerUtilisateur(id);
    const perms = await chargerPermissions(user.role);
    return { user, perms };
}
```

### Patterns async/await importants

```javascript
// 1. Parallèle avec Promise.all
async function chargerTout(userId) {
    // ❌ Séquentiel — lent (chaque await attend le précédent)
    // const user  = await chargerUtilisateur(userId); // 400ms
    // const perms = await chargerPermissions("admin"); // +200ms = 600ms total

    // ✅ Parallèle — bien plus rapide
    const [user, perms] = await Promise.all([
        chargerUtilisateur(userId),    // Ces deux démarrent
        chargerPermissions("admin")    // en même temps !
    ]);
    // Total : max(400, 200) = ~400ms seulement

    return { user, perms };
}

// 2. Boucle avec await
async function chargerSequentiellement(ids) {
    const resultats = [];
    for (const id of ids) {
        // Chaque await attend avant de passer au suivant
        const user = await chargerUtilisateur(id).catch(() => null);
        if (user) resultats.push(user);
    }
    return resultats;
}

// 3. Boucle parallèle avec map
async function chargerEnParallele(ids) {
    const promises = ids.map(id => chargerUtilisateur(id).catch(() => null));
    const resultats = await Promise.all(promises);
    return resultats.filter(Boolean);
}

// 4. async IIFE — exécuter immédiatement
(async () => {
    const user = await chargerUtilisateur(1);
    console.log("IIFE :", user.nom);
})();

// 5. Gestionnaire d'événements async (navigateur)
document?.getElementById("btn")?.addEventListener("click", async (e) => {
    e.target.disabled = true;
    try {
        const data = await chargerUtilisateur(1);
        console.log("Données :", data.nom);
    } finally {
        e.target.disabled = false;
    }
});

// 6. Exemple complet : Tableau de bord météo
function creerAPIMeteo() {
    const bd = {
        paris:     { temp: 18, desc: "Nuageux",  humidite: 72 },
        lyon:      { temp: 22, desc: "Soleil",   humidite: 55 },
        marseille: { temp: 26, desc: "Beau",     humidite: 45 },
        bordeaux:  { temp: 20, desc: "Nuageux",  humidite: 65 },
        lille:     { temp: 14, desc: "Pluvieux", humidite: 85 }
    };
    return {
        async getMeteo(ville) {
            await attendre(Math.random() * 300 + 100);
            const d = bd[ville.toLowerCase()];
            if (!d) throw new Error(`"${ville}" non supportée`);
            return { ville, ...d };
        }
    };
}

const apiMeteo = creerAPIMeteo();

async function tableauMeteo(villes) {
    console.log("🌍 Chargement météo pour :", villes.join(", "));
    console.time("chargement");

    const resultats = await Promise.allSettled(
        villes.map(v => apiMeteo.getMeteo(v))
    );

    console.timeEnd("chargement");
    console.log("\n" + "═".repeat(50));

    const succes = [];
    for (const r of resultats) {
        if (r.status === "fulfilled") {
            const m = r.value;
            succes.push(m);
            const ico = m.temp > 24 ? "☀️" : m.temp > 16 ? "⛅" : "🌧️";
            console.log(`${ico}  ${m.ville.padEnd(12)} ${m.temp}°C  ${m.desc}`);
        } else {
            console.log(`❌  ${r.reason.message}`);
        }
    }

    if (succes.length > 0) {
        const moy = (succes.reduce((s, v) => s + v.temp, 0) / succes.length).toFixed(1);
        console.log(`\n📊 Température moyenne : ${moy}°C`);
    }
}

tableauMeteo(["Paris", "Lyon", "Marseille", "Tokyo", "Lille"]);
```

---

## 5. Gestion des erreurs

### try/catch avec async/await

```javascript
// try/catch capture toutes les erreurs des await
async function chargerSecurise(userId) {
    try {
        const user = await chargerUtilisateur(userId);
        const perms = await chargerPermissions(user.role);
        return { user, perms, ok: true };
    } catch (erreur) {
        console.error("Erreur :", erreur.message);
        return { ok: false, message: erreur.message };
    } finally {
        console.log("Terminé (succès ou erreur)");
    }
}

// Erreurs personnalisées
class ErreurAPI extends Error {
    constructor(message, statusCode, endpoint) {
        super(message);
        this.name = "ErreurAPI";
        this.statusCode = statusCode;
        this.endpoint = endpoint;
    }
}

class ErreurAuth extends Error {
    constructor(message) {
        super(message);
        this.name = "ErreurAuth";
    }
}

async function appelAPI(endpoint, token) {
    if (!token) throw new ErreurAuth("Token manquant");
    await attendre(200);
    if (endpoint.includes("admin") && token !== "admin-token") {
        throw new ErreurAPI("Accès refusé", 403, endpoint);
    }
    return { donnees: `Résultat de ${endpoint}` };
}

async function testErreurs() {
    // Distinguer les types d'erreurs
    const tests = [
        { endpoint: "/api/data",       token: null },
        { endpoint: "/api/admin/users", token: "user-token" },
        { endpoint: "/api/data",       token: "user-token" }
    ];

    for (const t of tests) {
        try {
            const res = await appelAPI(t.endpoint, t.token);
            console.log(`✅ ${t.endpoint} → ${res.donnees}`);
        } catch (e) {
            if (e instanceof ErreurAuth) {
                console.log(`🔐 Auth: ${e.message}`);
            } else if (e instanceof ErreurAPI) {
                console.log(`🚫 API ${e.statusCode} sur ${e.endpoint}: ${e.message}`);
            } else {
                console.error(`💥 Inattendu: ${e.message}`);
            }
        }
    }
}

testErreurs();

// Promise avec retry automatique
async function avecReessai(fn, maxTentatives = 3, delaiBase = 500) {
    let derniereErreur;

    for (let tentative = 1; tentative <= maxTentatives; tentative++) {
        try {
            const resultat = await fn();
            if (tentative > 1) console.log(`✅ Succès à la tentative ${tentative}`);
            return resultat;
        } catch (err) {
            derniereErreur = err;
            console.log(`⚠️ Tentative ${tentative}/${maxTentatives} : ${err.message}`);
            if (tentative < maxTentatives) {
                await attendre(delaiBase * tentative); // Backoff exponentiel
            }
        }
    }

    throw new Error(`Échec définitif après ${maxTentatives} tentatives. Dernière : ${derniereErreur.message}`);
}

// Test : opération qui réussit après quelques tentatives
let essais = 0;
avecReessai(() => {
    essais++;
    if (essais < 3) return Promise.reject(new Error("Temporairement indisponible"));
    return Promise.resolve({ donnees: "Succès !" });
}, 5, 200)
.then(r => console.log("Résultat final :", r.donnees))
.catch(e => console.error("Définitivement échoué :", e.message));
```

---

## 6. Patterns avancés

### Concurrence limitée

```javascript
// Traiter beaucoup de tâches en parallèle, avec une limite
async function mapLimite(items, limite, fn) {
    const resultats = new Array(items.length);
    const file = [...items.entries()]; // [[0, item0], [1, item1], ...]

    async function traiterProchain() {
        while (file.length > 0) {
            const [index, item] = file.shift();
            resultats[index] = await fn(item).catch(e => ({ erreur: e.message }));
        }
    }

    // Lancer 'limite' workers en parallèle
    await Promise.all(
        Array.from({ length: Math.min(limite, items.length) }, traiterProchain)
    );

    return resultats;
}

// Test
async function traiterFichier(nom) {
    const duree = Math.random() * 800 + 200;
    await attendre(duree);
    return `${nom} traité (${Math.round(duree)}ms)`;
}

const fichiers = ["f1","f2","f3","f4","f5","f6","f7","f8","f9","f10"];

console.time("concurrence-3");
mapLimite(fichiers, 3, traiterFichier).then(res => {
    console.log(`Traités : ${res.length}`);
    console.timeEnd("concurrence-3");
});
```

### Emetteur d'événements asynchrone

```javascript
class EmetteurAsync {
    #abonnes = new Map();

    on(evt, cb) {
        if (!this.#abonnes.has(evt)) this.#abonnes.set(evt, []);
        this.#abonnes.get(evt).push(cb);
        return () => {
            const liste = this.#abonnes.get(evt) || [];
            this.#abonnes.set(evt, liste.filter(f => f !== cb));
        };
    }

    async emit(evt, ...args) {
        const liste = this.#abonnes.get(evt) || [];
        await Promise.all(liste.map(cb => Promise.resolve(cb(...args))));
    }

    once(evt, cb) {
        const wrapper = async (...args) => {
            desabonner();
            await cb(...args);
        };
        const desabonner = this.on(evt, wrapper);
    }
}

// Test
const bus = new EmetteurAsync();

bus.on("commande", async (commande) => {
    await attendre(100);
    console.log(`📦 Stock mis à jour pour commande #${commande.id}`);
});

bus.on("commande", async (commande) => {
    await attendre(50);
    console.log(`📧 Email de confirmation envoyé pour #${commande.id}`);
});

bus.once("connexion", async (user) => {
    console.log(`🔌 Première connexion de ${user.nom}`);
});

(async () => {
    await bus.emit("connexion", { nom: "Alice" }); // Déclenché
    await bus.emit("connexion", { nom: "Bob" });   // Ignoré (once)
    await bus.emit("commande", { id: 42, article: "Laptop" });
})();
```

---

## 7. Exercices pratiques

### Exercice 1 — Pipeline de données

```javascript
// Implémenter un pipeline de transformations asynchrones

function creerPipeline(...etapes) {
    return async function(donneeInitiale) {
        let resultat = donneeInitiale;
        for (const etape of etapes) {
            resultat = await etape(resultat);
        }
        return resultat;
    };
}

// Étapes du pipeline
const normaliserTexte = async texte => {
    await attendre(50);
    return texte.trim().toLowerCase();
};

const detecterLangue = async texte => {
    await attendre(100);
    const estFrancais = /[àâäéèêëîïôùûüç]/i.test(texte);
    return { texte, langue: estFrancais ? "fr" : "en" };
};

const analyserSentiment = async ({ texte, langue }) => {
    await attendre(150);
    const positif = ["bien", "super", "excellent", "parfait", "great", "good"].some(m => texte.includes(m));
    const negatif = ["mauvais", "horrible", "nul", "bad", "terrible"].some(m => texte.includes(m));
    return {
        texte,
        langue,
        sentiment: positif ? "positif" : negatif ? "négatif" : "neutre"
    };
};

const formaterResultat = async analyse => {
    await attendre(20);
    return {
        ...analyse,
        resume: `[${analyse.langue.toUpperCase()}] "${analyse.texte}" → ${analyse.sentiment}`,
        timestamp: new Date().toISOString()
    };
};

const analyserAvis = creerPipeline(
    normaliserTexte,
    detecterLangue,
    analyserSentiment,
    formaterResultat
);

// Test
const avis = [
    "  C'est super bien ! ",
    "Terrible product, very bad",
    "  Service correct  ",
    " Excellent, je recommande !"
];

(async () => {
    console.time("analyse");
    const resultats = await Promise.all(avis.map(analyserAvis));
    console.timeEnd("analyse");
    resultats.forEach(r => console.log(r.resume));
})();
```

### Exercice 2 — Système de cache async

```javascript
class CacheAsync {
    #cache = new Map();
    #dureeVieMs;

    constructor(dureeVieMs = 5000) {
        this.#dureeVieMs = dureeVieMs;
    }

    async get(cle, fnChargement) {
        const entree = this.#cache.get(cle);
        const maintenant = Date.now();

        if (entree && maintenant - entree.timestamp < this.#dureeVieMs) {
            console.log(`💾 Cache hit: ${cle}`);
            return entree.valeur;
        }

        console.log(`🌐 Cache miss: ${cle} — chargement...`);
        const valeur = await fnChargement();
        this.#cache.set(cle, { valeur, timestamp: maintenant });
        return valeur;
    }

    invalider(cle) {
        this.#cache.delete(cle);
    }

    vider() {
        this.#cache.clear();
    }

    get taille() {
        return this.#cache.size;
    }
}

// Test
const cache = new CacheAsync(3000); // 3 secondes de vie

async function chargerDepuisAPI(id) {
    await attendre(500); // Simuler latence
    return { id, nom: `Utilisateur ${id}`, ts: Date.now() };
}

(async () => {
    console.log("=== Test du cache ===");

    const u1 = await cache.get("user:1", () => chargerDepuisAPI(1));
    console.log(u1.nom);

    const u1b = await cache.get("user:1", () => chargerDepuisAPI(1)); // Cache hit !
    console.log(u1b.nom);

    const u2 = await cache.get("user:2", () => chargerDepuisAPI(2)); // Miss
    console.log(u2.nom);

    console.log("Taille cache:", cache.taille); // 2

    await attendre(3500); // Attendre expiration

    const u1c = await cache.get("user:1", () => chargerDepuisAPI(1)); // Miss (expiré)
    console.log("Rechargé :", u1c.nom);
})();
```

---

## 📚 Ressources

- [MDN — Programmation asynchrone](https://developer.mozilla.org/fr/docs/Learn/JavaScript/Asynchronous)
- [MDN — Promises](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [MDN — async/await](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Statements/async_function)
- [JavaScript.info — Callbacks](https://fr.javascript.info/callbacks)
- [JavaScript.info — Promises, async/await](https://fr.javascript.info/async)

---

## 🔑 Récapitulatif

| Technique | Avantages | Inconvénients | Quand l'utiliser |
|-----------|-----------|---------------|-----------------|
| Callbacks | Simple, universel | Callback Hell | Petites opérations, Event Listeners |
| Promises | Chaînable, `.catch()` | Verbeux | Librairies, compatibilité |
| async/await | Lisible, try/catch naturel | Nécessite contexte async | Code moderne, recommandé |

> ✅ **Règle d'or :** Utilisez `async/await` + `try/catch`. Utilisez `Promise.all()` pour le parallélisme.

---

**Suite du cours :** [11 — APIs Web →](../11-apis/README.md)
