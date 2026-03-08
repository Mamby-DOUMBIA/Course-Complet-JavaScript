# 16 — JavaScript côté serveur : Node.js

> **Niveau :** Avancé → Expert  
> **Durée estimée :** 4 heures  
> **Prérequis :** Toutes les sections précédentes, Node.js installé

---

## 1. Introduction à Node.js

Node.js est un **environnement d'exécution JavaScript** basé sur le moteur V8 de Chrome. Il permet d'exécuter JavaScript côté serveur — pour créer des API, des serveurs web, des outils CLI, etc.

```bash
# Vérifier l'installation
node --version   # v18.x.x ou supérieur
npm --version    # 9.x.x ou supérieur

# Exécuter un fichier JavaScript
node mon-script.js

# Mode interactif (REPL)
node
> 2 + 2      # 4
> process.version  # Version de Node.js
```

---

## 2. Modules Node.js

```javascript
// Node.js a son propre système de modules (CommonJS)
// Utiliser 'require' pour importer (ancienne façon)
// Utiliser 'import' pour les modules ES (moderne avec "type":"module" dans package.json)

// ── Modules intégrés (built-in) ───────────────────
const fs = require("fs");           // Système de fichiers
const path = require("path");       // Chemins de fichiers
const http = require("http");       // Serveur HTTP
const https = require("https");     // Serveur HTTPS
const os = require("os");           // Informations OS
const crypto = require("crypto");   // Cryptographie
const events = require("events");   // EventEmitter
const readline = require("readline"); // Lecture terminal

// Informations système
console.log("Plateforme :", os.platform()); // "linux", "darwin", "win32"
console.log("CPU :", os.cpus().length, "cœurs");
console.log("Mémoire totale :", Math.round(os.totalmem() / 1024 / 1024 / 1024), "Go");
console.log("Répertoire home :", os.homedir());
console.log("Hostname :", os.hostname());
```

---

## 3. Système de fichiers (fs)

```javascript
const fs = require("fs");
const path = require("path");

// ── Opérations synchrones (bloquantes — éviter en prod) ───
try {
    // Lire un fichier
    const contenu = fs.readFileSync("fichier.txt", "utf8");
    console.log(contenu);

    // Écrire un fichier (crée ou remplace)
    fs.writeFileSync("sortie.txt", "Contenu du fichier\n");

    // Ajouter à un fichier
    fs.appendFileSync("log.txt", `[${new Date().toISOString()}] Message\n`);

    // Vérifier l'existence
    const existe = fs.existsSync("fichier.txt");
    console.log("Existe :", existe);

    // Info sur un fichier
    const stats = fs.statSync("fichier.txt");
    console.log("Taille :", stats.size, "octets");
    console.log("Modifié :", stats.mtime);
    console.log("Est un fichier :", stats.isFile());
    console.log("Est un répertoire :", stats.isDirectory());

} catch (erreur) {
    console.error("Erreur :", erreur.message);
}

// ── Opérations asynchrones avec Promises (recommandé) ─────
const fsPromises = require("fs").promises;

async function gererFichiers() {
    try {
        // Créer un répertoire
        await fsPromises.mkdir("mon-dossier", { recursive: true });

        // Écrire un fichier
        await fsPromises.writeFile(
            path.join("mon-dossier", "data.json"),
            JSON.stringify({ version: "1.0", donnees: [1, 2, 3] }, null, 2),
            "utf8"
        );

        // Lire un fichier
        const contenu = await fsPromises.readFile(
            path.join("mon-dossier", "data.json"),
            "utf8"
        );
        const data = JSON.parse(contenu);
        console.log("Données lues :", data);

        // Lister un répertoire
        const fichiers = await fsPromises.readdir("mon-dossier");
        console.log("Fichiers :", fichiers);

        // Copier un fichier
        await fsPromises.copyFile(
            path.join("mon-dossier", "data.json"),
            path.join("mon-dossier", "data-backup.json")
        );

        // Supprimer un fichier
        await fsPromises.unlink(path.join("mon-dossier", "data-backup.json"));

        // Supprimer un répertoire (récursif)
        // await fsPromises.rm("mon-dossier", { recursive: true });

    } catch (erreur) {
        console.error("Erreur fichier :", erreur.message);
    }
}

gererFichiers();

// ── Streams — pour les grands fichiers ────────────────────
const readable = fs.createReadStream("grand-fichier.csv", { encoding: "utf8" });
const writable = fs.createWriteStream("copie.csv");

let lignes = 0;
readable.on("data", chunk => {
    lignes += chunk.split("\n").length;
    writable.write(chunk);
});
readable.on("end", () => {
    writable.end();
    console.log(`${lignes} lignes copiées`);
});
readable.on("error", err => console.error("Erreur lecture :", err.message));
```

---

## 4. Créer un serveur HTTP

```javascript
// ══════════════════════════════════════════════════
// Serveur HTTP de base (sans framework)
// ══════════════════════════════════════════════════
const http = require("http");
const fs = require("fs");
const path = require("path");
const url = require("url");

// Types MIME courants
const MIME_TYPES = {
    ".html": "text/html; charset=utf-8",
    ".css": "text/css",
    ".js": "application/javascript",
    ".json": "application/json",
    ".png": "image/png",
    ".jpg": "image/jpeg",
    ".svg": "image/svg+xml",
    ".ico": "image/x-icon"
};

const serveur = http.createServer((req, res) => {
    console.log(`${req.method} ${req.url}`);

    // Parser l'URL
    const { pathname, query } = url.parse(req.url, true);

    // Routing basique
    if (pathname === "/" || pathname === "/index.html") {
        res.writeHead(200, { "Content-Type": "text/html; charset=utf-8" });
        res.end(`
            <!DOCTYPE html>
            <html lang="fr">
            <head><meta charset="UTF-8"><title>Mon Serveur Node.js</title></head>
            <body>
                <h1>🟢 Serveur Node.js opérationnel !</h1>
                <p>Routes disponibles :</p>
                <ul>
                    <li><a href="/api/utilisateurs">GET /api/utilisateurs</a></li>
                    <li><a href="/api/heure">GET /api/heure</a></li>
                </ul>
            </body>
            </html>
        `);
        return;
    }

    if (pathname === "/api/utilisateurs") {
        const utilisateurs = [
            { id: 1, nom: "Alice", email: "alice@example.com", role: "admin" },
            { id: 2, nom: "Bob", email: "bob@example.com", role: "user" },
            { id: 3, nom: "Charlie", email: "charlie@example.com", role: "user" }
        ];

        // Filtrer par rôle si précisé
        const role = query.role;
        const resultat = role ? utilisateurs.filter(u => u.role === role) : utilisateurs;

        res.writeHead(200, {
            "Content-Type": "application/json",
            "Access-Control-Allow-Origin": "*" // CORS
        });
        res.end(JSON.stringify({ succes: true, total: resultat.length, donnees: resultat }, null, 2));
        return;
    }

    if (pathname === "/api/heure") {
        res.writeHead(200, { "Content-Type": "application/json" });
        res.end(JSON.stringify({
            timestamp: Date.now(),
            heure: new Date().toISOString(),
            heureFR: new Date().toLocaleString("fr-FR", { timeZone: "Europe/Paris" })
        }));
        return;
    }

    // Servir des fichiers statiques
    const cheminFichier = path.join(__dirname, "public", pathname);
    const extension = path.extname(cheminFichier);

    if (fs.existsSync(cheminFichier) && fs.statSync(cheminFichier).isFile()) {
        const mimeType = MIME_TYPES[extension] || "application/octet-stream";
        res.writeHead(200, { "Content-Type": mimeType });
        fs.createReadStream(cheminFichier).pipe(res);
        return;
    }

    // 404
    res.writeHead(404, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ erreur: `Route non trouvée : ${pathname}` }));
});

const PORT = process.env.PORT || 3000;
serveur.listen(PORT, () => {
    console.log(`✅ Serveur démarré sur http://localhost:${PORT}`);
    console.log(`Arrêter avec Ctrl+C`);
});

// Gestion propre de l'arrêt
process.on("SIGINT", () => {
    console.log("\n⏹️ Arrêt du serveur...");
    serveur.close(() => {
        console.log("Serveur fermé.");
        process.exit(0);
    });
});
```

---

## 5. API REST avec Express.js

```bash
# Initialiser un nouveau projet
mkdir mon-api && cd mon-api
npm init -y

# Installer Express
npm install express
npm install --save-dev nodemon  # Rechargement automatique
```

```javascript
// server.js — API REST complète avec Express
const express = require("express");
const path = require("path");

const app = express();
const PORT = process.env.PORT || 3000;

// ── Middlewares ────────────────────────────────────
app.use(express.json());      // Parser les corps JSON
app.use(express.urlencoded({ extended: true })); // Parser les formulaires
app.use(express.static(path.join(__dirname, "public"))); // Fichiers statiques

// Middleware de logging
app.use((req, res, next) => {
    const debut = Date.now();
    res.on("finish", () => {
        const duree = Date.now() - debut;
        console.log(`${req.method} ${req.path} → ${res.statusCode} (${duree}ms)`);
    });
    next(); // Passer au middleware suivant
});

// Middleware CORS
app.use((req, res, next) => {
    res.header("Access-Control-Allow-Origin", "*");
    res.header("Access-Control-Allow-Headers", "Content-Type, Authorization");
    res.header("Access-Control-Allow-Methods", "GET, POST, PUT, PATCH, DELETE");
    if (req.method === "OPTIONS") { res.sendStatus(200); return; }
    next();
});

// ── Base de données simulée ────────────────────────
let utilisateurs = [
    { id: 1, nom: "Alice Dupont", email: "alice@example.com", role: "admin", actif: true },
    { id: 2, nom: "Bob Martin", email: "bob@example.com", role: "user", actif: true },
    { id: 3, nom: "Charlie Bernard", email: "charlie@example.com", role: "user", actif: false }
];
let prochainId = 4;

// Middleware de validation
function validerUtilisateur(req, res, next) {
    const { nom, email } = req.body;
    const erreurs = [];

    if (!nom || nom.trim().length < 2) erreurs.push("Nom requis (min 2 car.)");
    if (!email || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) erreurs.push("Email invalide");

    if (erreurs.length > 0) {
        return res.status(400).json({ erreur: "Validation échouée", details: erreurs });
    }
    next();
}

// ── Routes ─────────────────────────────────────────

// GET /api/utilisateurs — Lister tous les utilisateurs
app.get("/api/utilisateurs", (req, res) => {
    let resultats = [...utilisateurs];

    // Filtres via query string
    if (req.query.role) resultats = resultats.filter(u => u.role === req.query.role);
    if (req.query.actif !== undefined) resultats = resultats.filter(u => u.actif === (req.query.actif === "true"));

    // Tri
    if (req.query.tri) {
        const champ = req.query.tri;
        const ordre = req.query.ordre === "desc" ? -1 : 1;
        resultats.sort((a, b) => (a[champ] < b[champ] ? -1 : 1) * ordre);
    }

    // Pagination
    const page = parseInt(req.query.page) || 1;
    const limite = parseInt(req.query.limite) || 10;
    const debut = (page - 1) * limite;
    const pagine = resultats.slice(debut, debut + limite);

    res.json({
        succes: true,
        total: resultats.length,
        page,
        limite,
        pages: Math.ceil(resultats.length / limite),
        donnees: pagine
    });
});

// GET /api/utilisateurs/:id — Un utilisateur spécifique
app.get("/api/utilisateurs/:id", (req, res) => {
    const id = parseInt(req.params.id);
    if (isNaN(id)) return res.status(400).json({ erreur: "ID invalide" });

    const utilisateur = utilisateurs.find(u => u.id === id);
    if (!utilisateur) return res.status(404).json({ erreur: `Utilisateur ${id} non trouvé` });

    res.json({ succes: true, donnees: utilisateur });
});

// POST /api/utilisateurs — Créer un utilisateur
app.post("/api/utilisateurs", validerUtilisateur, (req, res) => {
    const { nom, email, role = "user" } = req.body;

    // Vérifier l'unicité de l'email
    if (utilisateurs.some(u => u.email === email)) {
        return res.status(409).json({ erreur: "Cet email est déjà utilisé" });
    }

    const nouvelUtilisateur = {
        id: prochainId++,
        nom: nom.trim(),
        email: email.toLowerCase().trim(),
        role,
        actif: true,
        creeA: new Date().toISOString()
    };

    utilisateurs.push(nouvelUtilisateur);
    res.status(201).json({ succes: true, message: "Utilisateur créé", donnees: nouvelUtilisateur });
});

// PUT /api/utilisateurs/:id — Remplacer un utilisateur
app.put("/api/utilisateurs/:id", validerUtilisateur, (req, res) => {
    const id = parseInt(req.params.id);
    const index = utilisateurs.findIndex(u => u.id === id);

    if (index === -1) return res.status(404).json({ erreur: `Utilisateur ${id} non trouvé` });

    const { nom, email, role = "user", actif = true } = req.body;
    utilisateurs[index] = { id, nom, email, role, actif, modifieA: new Date().toISOString() };

    res.json({ succes: true, message: "Utilisateur mis à jour", donnees: utilisateurs[index] });
});

// PATCH /api/utilisateurs/:id — Modification partielle
app.patch("/api/utilisateurs/:id", (req, res) => {
    const id = parseInt(req.params.id);
    const index = utilisateurs.findIndex(u => u.id === id);

    if (index === -1) return res.status(404).json({ erreur: `Utilisateur ${id} non trouvé` });

    utilisateurs[index] = {
        ...utilisateurs[index],
        ...req.body,
        id, // S'assurer que l'ID ne peut pas être modifié
        modifieA: new Date().toISOString()
    };

    res.json({ succes: true, message: "Utilisateur modifié", donnees: utilisateurs[index] });
});

// DELETE /api/utilisateurs/:id — Supprimer un utilisateur
app.delete("/api/utilisateurs/:id", (req, res) => {
    const id = parseInt(req.params.id);
    const index = utilisateurs.findIndex(u => u.id === id);

    if (index === -1) return res.status(404).json({ erreur: `Utilisateur ${id} non trouvé` });

    utilisateurs.splice(index, 1);
    res.status(200).json({ succes: true, message: `Utilisateur ${id} supprimé` });
});

// GET /api/stats — Statistiques
app.get("/api/stats", (req, res) => {
    const stats = {
        total: utilisateurs.length,
        actifs: utilisateurs.filter(u => u.actif).length,
        inactifs: utilisateurs.filter(u => !u.actif).length,
        parRole: utilisateurs.reduce((acc, u) => {
            acc[u.role] = (acc[u.role] || 0) + 1;
            return acc;
        }, {})
    };
    res.json({ succes: true, stats });
});

// ── Gestion des erreurs ────────────────────────────

// Route 404
app.use((req, res) => {
    res.status(404).json({ erreur: `Route non trouvée : ${req.method} ${req.path}` });
});

// Middleware d'erreur global (4 paramètres obligatoires)
app.use((err, req, res, next) => {
    console.error("Erreur serveur :", err.stack);
    res.status(500).json({
        erreur: "Erreur interne du serveur",
        message: process.env.NODE_ENV === "development" ? err.message : undefined
    });
});

// ── Démarrer le serveur ────────────────────────────
app.listen(PORT, () => {
    console.log(`✅ API démarrée sur http://localhost:${PORT}`);
    console.log("\nRoutes disponibles :");
    console.log("  GET    /api/utilisateurs");
    console.log("  GET    /api/utilisateurs/:id");
    console.log("  POST   /api/utilisateurs");
    console.log("  PUT    /api/utilisateurs/:id");
    console.log("  PATCH  /api/utilisateurs/:id");
    console.log("  DELETE /api/utilisateurs/:id");
    console.log("  GET    /api/stats");
});

module.exports = app; // Pour les tests
```

---

## 📚 Ressources

- [Node.js — Documentation officielle](https://nodejs.org/en/docs)
- [Express.js — Documentation](https://expressjs.com/fr/)
- [MDN — HTTP](https://developer.mozilla.org/fr/docs/Web/HTTP)
- [REST API Tutorial](https://restfulapi.net/)

---

**Suite du cours :** [17 — Écosystème JavaScript →](../17-ecosystem/README.md)
