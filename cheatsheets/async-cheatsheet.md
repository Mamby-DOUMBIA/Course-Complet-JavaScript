# 📋 Mémo JavaScript Asynchrone

## Event Loop en bref

```
Call Stack   →  Exécution synchrone
Microtasks   →  Promises, queueMicrotask() (avant macrotasks)
Macrotasks   →  setTimeout, setInterval, fetch callbacks
```

## Callbacks

```javascript
setTimeout(() => console.log("après 1s"), 1000)
setInterval(() => console.log("toutes les 2s"), 2000)
clearTimeout(id)
clearInterval(id)

// Callback pattern
function charger(url, onSucces, onErreur) {
    // ...
    onSucces(donnees);
    // ou
    onErreur(new Error("..."));
}
```

## Promises

```javascript
// Créer
const p = new Promise((resolve, reject) => {
    // resolve(valeur) — succès
    // reject(erreur) — échec
});

// Consommer
p.then(val => /* succès */)
 .catch(err => /* erreur */)
 .finally(() => /* toujours */)

// Chaîner
fetch(url)
    .then(r => r.json())
    .then(data => traiter(data))
    .catch(err => gererErreur(err))

// Combiner
Promise.all([p1, p2, p3])         // Attend toutes, échoue si une échoue
Promise.allSettled([p1, p2])      // Attend toutes, succès ou échec
Promise.race([p1, p2])            // Première résolue (succès ou erreur)
Promise.any([p1, p2])             // Première réussie (ignore les échecs)

// Créer directement résolue/rejetée
Promise.resolve(valeur)
Promise.reject(new Error("..."))
```

## async/await

```javascript
async function fn() {
    // Retourne toujours une Promise !
    const data = await autrePromise();
    return data;
}

// try/catch pour gérer les erreurs
async function securise() {
    try {
        const res = await fetch(url);
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return await res.json();
    } catch (err) {
        console.error(err);
        return null;
    } finally {
        console.log("Terminé");
    }
}

// Parallèle avec async/await
const [a, b, c] = await Promise.all([fn1(), fn2(), fn3()]);

// Séquentiel (plus lent)
const a = await fn1();
const b = await fn2();
const c = await fn3();
```

## Patterns essentiels

```javascript
// Timeout
const withTimeout = (p, ms) =>
    Promise.race([p, new Promise((_, r) => setTimeout(() => r(new Error("Timeout")), ms))]);

// Retry
async function retry(fn, attempts = 3, delay = 1000) {
    for (let i = 0; i < attempts; i++) {
        try { return await fn(); }
        catch (e) {
            if (i === attempts - 1) throw e;
            await new Promise(r => setTimeout(r, delay * (i + 1)));
        }
    }
}

// Annuler avec AbortController
const ctrl = new AbortController();
fetch(url, { signal: ctrl.signal });
ctrl.abort(); // Annuler

// Async generator
async function* paginer(baseUrl) {
    let page = 1;
    while (true) {
        const data = await fetch(`${baseUrl}?page=${page++}`).then(r => r.json());
        if (data.length === 0) return;
        yield data;
    }
}

for await (const page of paginer("/api/items")) {
    console.log(page);
}
```

## Fetch API

```javascript
// GET
const data = await fetch(url).then(r => {
    if (!r.ok) throw new Error(`HTTP ${r.status}`);
    return r.json();
});

// POST JSON
const res = await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(payload)
});

// Paramètres URL
const params = new URLSearchParams({ page: 1, limit: 10 });
fetch(`${url}?${params}`)

// Headers
const res = await fetch(url, {
    headers: {
        "Authorization": `Bearer ${token}`,
        "Accept": "application/json"
    }
});

// Lire différents types de réponse
await res.json()        // Objet JavaScript
await res.text()        // Chaîne de caractères
await res.blob()        // Fichier/image
await res.formData()    // Données de formulaire

// Vérifier Content-Type
res.headers.get("Content-Type")
```

## localStorage async pattern

```javascript
// Wrapper simple
const storage = {
    get: (k, def = null) => {
        try { return JSON.parse(localStorage.getItem(k) ?? "null") ?? def; }
        catch { return def; }
    },
    set: (k, v) => {
        try { localStorage.setItem(k, JSON.stringify(v)); return true; }
        catch { return false; }
    },
    delete: k => localStorage.removeItem(k),
};
```
