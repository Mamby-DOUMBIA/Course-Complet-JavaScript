# 11 — APIs Web : Fetch, localStorage et Cookies

> **Niveau :** Avancé  
> **Durée estimée :** 4 heures  
> **Prérequis :** Section 10

---

## 1. Fetch API — Requêtes HTTP modernes

```javascript
// ══════════════════════════════════════════════════
// fetch() — La méthode moderne pour les requêtes HTTP
// Remplace l'ancien XMLHttpRequest (XHR)
// ══════════════════════════════════════════════════

// GET — Récupérer des données
async function obtenirUtilisateurs() {
    try {
        // fetch() retourne une Promise<Response>
        const reponse = await fetch("https://jsonplaceholder.typicode.com/users");

        // Vérifier le statut HTTP
        if (!reponse.ok) {
            throw new Error(`Erreur HTTP : ${reponse.status} ${reponse.statusText}`);
        }

        // Lire le corps de la réponse
        const utilisateurs = await reponse.json(); // Promise<any>
        console.log(`${utilisateurs.length} utilisateurs reçus`);
        return utilisateurs;

    } catch (erreur) {
        if (erreur.name === "TypeError") {
            console.error("Erreur réseau :", erreur.message);
        } else {
            console.error("Erreur :", erreur.message);
        }
        throw erreur;
    }
}

// POST — Envoyer des données
async function creerUtilisateur(donnees) {
    const reponse = await fetch("https://jsonplaceholder.typicode.com/users", {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
            "Authorization": "Bearer mon-token-jwt",
            "Accept": "application/json"
        },
        body: JSON.stringify(donnees)
    });

    if (!reponse.ok) throw new Error(`Erreur : ${reponse.status}`);
    return await reponse.json();
}

// PUT — Remplacer une ressource
async function modifierUtilisateur(id, donnees) {
    const reponse = await fetch(`https://jsonplaceholder.typicode.com/users/${id}`, {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(donnees)
    });
    if (!reponse.ok) throw new Error(`Erreur : ${reponse.status}`);
    return await reponse.json();
}

// PATCH — Modifier partiellement une ressource
async function modifierPartiellement(id, champsPatch) {
    const reponse = await fetch(`https://jsonplaceholder.typicode.com/users/${id}`, {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(champsPatch)
    });
    if (!reponse.ok) throw new Error(`Erreur : ${reponse.status}`);
    return await reponse.json();
}

// DELETE — Supprimer une ressource
async function supprimerUtilisateur(id) {
    const reponse = await fetch(`https://jsonplaceholder.typicode.com/users/${id}`, {
        method: "DELETE"
    });
    if (!reponse.ok) throw new Error(`Erreur : ${reponse.status}`);
    console.log(`Utilisateur ${id} supprimé`);
}

// Classe API Client réutilisable
class APIClient {
    constructor(urlBase) {
        this.urlBase = urlBase;
        this.headers = { "Content-Type": "application/json" };
    }

    setToken(token) {
        this.headers["Authorization"] = `Bearer ${token}`;
    }

    async requete(methode, chemin, corps = null) {
        const options = { method: methode, headers: this.headers };
        if (corps) options.body = JSON.stringify(corps);

        const reponse = await fetch(`${this.urlBase}${chemin}`, options);

        if (!reponse.ok) {
            const erreurData = await reponse.json().catch(() => ({}));
            throw new Error(erreurData.message || `HTTP ${reponse.status}`);
        }

        const contentType = reponse.headers.get("content-type");
        if (contentType?.includes("application/json")) {
            return reponse.json();
        }
        return reponse.text();
    }

    get(chemin) { return this.requete("GET", chemin); }
    post(chemin, corps) { return this.requete("POST", chemin, corps); }
    put(chemin, corps) { return this.requete("PUT", chemin, corps); }
    patch(chemin, corps) { return this.requete("PATCH", chemin, corps); }
    delete(chemin) { return this.requete("DELETE", chemin); }
}

const api = new APIClient("https://jsonplaceholder.typicode.com");

async function demo() {
    const users = await api.get("/users");
    console.log("Utilisateurs :", users.slice(0, 3).map(u => u.name));

    const nouveau = await api.post("/posts", {
        title: "Mon article",
        body: "Contenu...",
        userId: 1
    });
    console.log("Créé :", nouveau.id);
}

demo();
```

---

## 2. localStorage et sessionStorage

```javascript
// ══════════════════════════════════════════════════
// localStorage : données persistantes (restent après fermeture)
// sessionStorage : données de session (effacées à la fermeture)
// Les deux ont la même API !
// ══════════════════════════════════════════════════

// ── setItem : stocker une valeur ─────────────────
localStorage.setItem("prenom", "Alice");
localStorage.setItem("theme", "sombre");

// IMPORTANT : localStorage stocke uniquement des CHAÎNES
// Pour stocker des objets, utiliser JSON
const preferences = {
    theme: "sombre",
    langue: "fr",
    notifications: true,
    taillePolice: 16
};
localStorage.setItem("preferences", JSON.stringify(preferences));

// ── getItem : récupérer une valeur ───────────────
const prenom = localStorage.getItem("prenom"); // "Alice"
const inconnu = localStorage.getItem("inexistant"); // null

// Récupérer et parser un objet
const prefsStockees = localStorage.getItem("preferences");
const prefs = prefsStockees ? JSON.parse(prefsStockees) : null;
console.log(prefs?.theme); // "sombre"

// ── removeItem : supprimer une entrée ────────────
localStorage.removeItem("prenom");

// ── clear : vider tout le localStorage ───────────
// localStorage.clear(); // Attention — supprime TOUT !

// ── Vérifier l'existence ─────────────────────────
if (localStorage.getItem("token") !== null) {
    console.log("Utilisateur connecté");
}

// ── Parcourir le localStorage ────────────────────
console.log("Nombre d'entrées :", localStorage.length);

for (let i = 0; i < localStorage.length; i++) {
    const cle = localStorage.key(i);
    const valeur = localStorage.getItem(cle);
    console.log(`${cle}: ${valeur}`);
}

// Classe de gestion du stockage
class StockageLocal {
    constructor(prefixe = "app_") {
        this.prefixe = prefixe;
    }

    #cle(nom) { return `${this.prefixe}${nom}`; }

    definir(nom, valeur, expiration = null) {
        const entree = {
            valeur,
            timestamp: Date.now(),
            expiration: expiration ? Date.now() + expiration * 1000 : null
        };
        localStorage.setItem(this.#cle(nom), JSON.stringify(entree));
    }

    obtenir(nom) {
        const entree = localStorage.getItem(this.#cle(nom));
        if (!entree) return null;

        try {
            const { valeur, expiration } = JSON.parse(entree);
            if (expiration && Date.now() > expiration) {
                this.supprimer(nom);
                return null;
            }
            return valeur;
        } catch {
            return null;
        }
    }

    supprimer(nom) {
        localStorage.removeItem(this.#cle(nom));
    }

    existe(nom) {
        return this.obtenir(nom) !== null;
    }
}

const stockage = new StockageLocal("monapp_");
stockage.definir("utilisateur", { nom: "Alice", role: "admin" });
stockage.definir("cache_api", { donnees: [] }, 300); // Expire dans 5 minutes

console.log(stockage.obtenir("utilisateur")); // { nom: "Alice", role: "admin" }
console.log(stockage.existe("cache_api"));   // true

// Écouter les changements (entre onglets !)
window.addEventListener("storage", (e) => {
    console.log(`Clé modifiée : ${e.key}`);
    console.log(`Ancienne valeur : ${e.oldValue}`);
    console.log(`Nouvelle valeur : ${e.newValue}`);
});
```

---

## 3. Cookies

```javascript
// ══════════════════════════════════════════════════
// Cookies : données stockées dans le navigateur
// Envoyées automatiquement avec chaque requête HTTP
// Utiles pour l'authentification, le tracking...
// ══════════════════════════════════════════════════

// Lire tous les cookies
console.log(document.cookie); // "nom=Alice; theme=sombre; session=abc123"

// Classe utilitaire pour les cookies
class Cookies {
    static definir(nom, valeur, options = {}) {
        const {
            expiration = null,  // Date d'expiration (Date object)
            jours = null,       // Durée en jours
            chemin = "/",
            domaine = "",
            secure = false,
            sameSite = "Lax"
        } = options;

        let cookie = `${encodeURIComponent(nom)}=${encodeURIComponent(valeur)}`;

        if (jours) {
            const date = new Date();
            date.setTime(date.getTime() + jours * 24 * 60 * 60 * 1000);
            cookie += `; expires=${date.toUTCString()}`;
        } else if (expiration) {
            cookie += `; expires=${expiration.toUTCString()}`;
        }

        cookie += `; path=${chemin}`;
        if (domaine) cookie += `; domain=${domaine}`;
        if (secure) cookie += `; Secure`;
        cookie += `; SameSite=${sameSite}`;

        document.cookie = cookie;
    }

    static obtenir(nom) {
        const nomEncode = encodeURIComponent(nom);
        const cookies = document.cookie.split("; ");

        for (const cookie of cookies) {
            const [cle, valeur] = cookie.split("=");
            if (cle === nomEncode) {
                return decodeURIComponent(valeur);
            }
        }
        return null;
    }

    static supprimer(nom, chemin = "/") {
        this.definir(nom, "", { jours: -1, chemin });
    }

    static existe(nom) {
        return this.obtenir(nom) !== null;
    }

    static tousLesCookies() {
        if (!document.cookie) return {};
        return Object.fromEntries(
            document.cookie.split("; ").map(c => {
                const [cle, ...vals] = c.split("=");
                return [decodeURIComponent(cle), decodeURIComponent(vals.join("="))];
            })
        );
    }
}

// Utilisation
Cookies.definir("userId", "12345", { jours: 7, secure: true });
Cookies.definir("theme", "sombre");
Cookies.definir("sessionId", "abc-xyz-123", { secure: true, sameSite: "Strict" });

console.log(Cookies.obtenir("userId"));  // "12345"
console.log(Cookies.tousLesCookies());  // { userId: "12345", theme: "sombre", ... }

Cookies.supprimer("theme");

// localStorage vs sessionStorage vs Cookies
// ┌──────────────────┬──────────┬────────────┬──────────────┐
// │ Caractéristique  │ localStorage│sessionStorage│ Cookies  │
// ├──────────────────┼──────────┼────────────┼──────────────┤
// │ Capacité         │ ~5-10 MB │ ~5-10 MB   │ ~4 KB        │
// │ Persistance      │ Permanent│ Session    │ Configurable │
// │ Accessible côté  │ Client   │ Client     │ Client+Serveur│
// │ Envoyé avec HTTP │ Non      │ Non        │ Oui          │
// │ Partage onglets  │ Oui      │ Non        │ Oui          │
// └──────────────────┴──────────┴────────────┴──────────────┘
```

---

## 4. Exercice pratique — Application météo avec API

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Météo App</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body { font-family: 'Segoe UI', sans-serif; background: linear-gradient(135deg, #1a1a2e, #16213e); color: white; min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 20px; }
        .app { max-width: 500px; width: 100%; }
        h1 { text-align: center; font-size: 2em; margin-bottom: 25px; }
        .recherche { display: flex; gap: 10px; margin-bottom: 25px; }
        .recherche input { flex: 1; padding: 12px 16px; border: none; border-radius: 25px; background: rgba(255,255,255,0.15); color: white; font-size: 16px; outline: none; }
        .recherche input::placeholder { color: rgba(255,255,255,0.6); }
        .recherche button { padding: 12px 20px; background: #a29bfe; border: none; border-radius: 25px; color: #1a1a2e; font-weight: bold; cursor: pointer; }
        .carte-meteo { background: rgba(255,255,255,0.1); backdrop-filter: blur(10px); border-radius: 20px; padding: 30px; text-align: center; display: none; }
        .carte-meteo.visible { display: block; }
        .ville { font-size: 1.8em; font-weight: bold; margin-bottom: 5px; }
        .date { opacity: 0.7; margin-bottom: 20px; }
        .temp { font-size: 5em; font-weight: 300; margin: 10px 0; }
        .description { font-size: 1.2em; margin-bottom: 25px; text-transform: capitalize; }
        .details { display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; }
        .detail { background: rgba(255,255,255,0.1); border-radius: 12px; padding: 12px; }
        .detail-label { font-size: 0.8em; opacity: 0.7; margin-bottom: 5px; }
        .detail-valeur { font-size: 1.2em; font-weight: bold; }
        .historique { margin-top: 20px; }
        .historique h3 { margin-bottom: 10px; opacity: 0.8; }
        .historique-item { background: rgba(255,255,255,0.05); padding: 8px 12px; border-radius: 8px; margin-bottom: 5px; cursor: pointer; display: flex; justify-content: space-between; align-items: center; }
        .historique-item:hover { background: rgba(255,255,255,0.1); }
        .erreur { background: rgba(231, 76, 60, 0.3); border-radius: 12px; padding: 15px; text-align: center; display: none; }
        .erreur.visible { display: block; }
        .loading { text-align: center; padding: 20px; display: none; }
        .loading.visible { display: block; }
        @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.5; } }
        .loading { animation: pulse 1s infinite; }
    </style>
</head>
<body>
<div class="app">
    <h1>🌤️ Météo</h1>
    <div class="recherche">
        <input type="text" id="input-ville" placeholder="Entrez une ville..." autocomplete="off">
        <button id="btn-recherche">Rechercher</button>
    </div>
    <div class="loading" id="loading">⏳ Chargement...</div>
    <div class="erreur" id="erreur"></div>
    <div class="carte-meteo" id="carte-meteo">
        <div class="ville" id="nom-ville"></div>
        <div class="date" id="date-locale"></div>
        <div class="temp" id="temperature"></div>
        <div class="description" id="description"></div>
        <div class="details">
            <div class="detail"><div class="detail-label">💧 Humidité</div><div class="detail-valeur" id="humidite"></div></div>
            <div class="detail"><div class="detail-label">💨 Vent</div><div class="detail-valeur" id="vent"></div></div>
            <div class="detail"><div class="detail-label">🌡️ Ressenti</div><div class="detail-valeur" id="ressenti"></div></div>
        </div>
    </div>
    <div class="historique" id="historique" style="display:none">
        <h3>🕓 Recherches récentes</h3>
        <div id="liste-historique"></div>
    </div>
</div>

<script>
    // Note: Pour utiliser l'API réelle, inscrivez-vous sur openweathermap.org
    // et remplacez VOTRE_CLE_API par votre clé gratuite
    const CLE_API = "VOTRE_CLE_API";
    const URL_API = "https://api.openweathermap.org/data/2.5/weather";

    // Données de démo si pas de clé API
    const DEMO = {
        paris: { ville: "Paris", pays: "FR", temp: 18, ressenti: 16, description: "nuageux", humidite: 72, vent: 15 },
        lyon: { ville: "Lyon", pays: "FR", temp: 22, ressenti: 21, description: "ensoleillé", humidite: 55, vent: 10 },
        marseille: { ville: "Marseille", pays: "FR", temp: 26, ressenti: 25, description: "beau temps", humidite: 45, vent: 20 }
    };

    const EMOJIS_METEO = {
        "ensoleillé": "☀️", "beau temps": "🌞", "nuageux": "☁️",
        "partiellement nuageux": "⛅", "pluie": "🌧️", "neige": "❄️",
        "orage": "⛈️", "brouillard": "🌫️"
    };

    const inputVille = document.getElementById("input-ville");
    const btnRecherche = document.getElementById("btn-recherche");
    const carteMeteo = document.getElementById("carte-meteo");
    const erreurDiv = document.getElementById("erreur");
    const loadingDiv = document.getElementById("loading");

    const CLES_STOCKAGE = "meteo_historique";
    let historique = JSON.parse(localStorage.getItem(CLES_STOCKAGE) || "[]");

    function afficherEtat(etat, message = "") {
        [carteMeteo, erreurDiv, loadingDiv].forEach(el => el.classList.remove("visible"));
        if (etat === "loading") loadingDiv.classList.add("visible");
        if (etat === "erreur") { erreurDiv.textContent = message; erreurDiv.classList.add("visible"); }
        if (etat === "meteo") carteMeteo.classList.add("visible");
    }

    async function rechercherMeteo(ville) {
        afficherEtat("loading");
        await new Promise(r => setTimeout(r, 600)); // Simuler le réseau

        const villeNorm = ville.toLowerCase().trim();
        const data = DEMO[villeNorm] || DEMO[Object.keys(DEMO).find(k => k.includes(villeNorm))];

        if (!data) {
            afficherEtat("erreur", `❌ Ville "${ville}" non trouvée. Essayez : Paris, Lyon, Marseille`);
            return;
        }

        afficherMeteo(data);
        ajouterHistorique(ville);
    }

    function afficherMeteo(data) {
        const emoji = EMOJIS_METEO[data.description] || "🌡️";
        document.getElementById("nom-ville").textContent = `${data.ville}, ${data.pays}`;
        document.getElementById("date-locale").textContent = new Date().toLocaleDateString("fr-FR", { weekday: "long", day: "numeric", month: "long" });
        document.getElementById("temperature").textContent = `${emoji} ${data.temp}°C`;
        document.getElementById("description").textContent = data.description;
        document.getElementById("humidite").textContent = `${data.humidite}%`;
        document.getElementById("vent").textContent = `${data.vent} km/h`;
        document.getElementById("ressenti").textContent = `${data.ressenti}°C`;
        afficherEtat("meteo");
    }

    function ajouterHistorique(ville) {
        historique = [ville, ...historique.filter(h => h.toLowerCase() !== ville.toLowerCase())].slice(0, 5);
        localStorage.setItem(CLES_STOCKAGE, JSON.stringify(historique));
        afficherHistorique();
    }

    function afficherHistorique() {
        const listeDiv = document.getElementById("liste-historique");
        const histDiv = document.getElementById("historique");
        if (historique.length === 0) { histDiv.style.display = "none"; return; }
        histDiv.style.display = "block";
        listeDiv.innerHTML = historique.map(v => `
            <div class="historique-item" onclick="rechercherMeteo('${v}')">
                <span>🌍 ${v}</span><span>→</span>
            </div>`).join("");
    }

    btnRecherche.addEventListener("click", () => {
        const ville = inputVille.value.trim();
        if (ville) rechercherMeteo(ville);
    });

    inputVille.addEventListener("keypress", e => {
        if (e.key === "Enter") {
            const ville = inputVille.value.trim();
            if (ville) rechercherMeteo(ville);
        }
    });

    // Restaurer l'historique au chargement
    afficherHistorique();
    if (historique.length > 0) rechercherMeteo(historique[0]);
    else rechercherMeteo("Paris");
</script>
</body>
</html>
```

---

## 📚 Ressources

- [MDN — Fetch API](https://developer.mozilla.org/fr/docs/Web/API/Fetch_API)
- [MDN — localStorage](https://developer.mozilla.org/fr/docs/Web/API/Window/localStorage)
- [MDN — Cookies](https://developer.mozilla.org/fr/docs/Web/HTTP/Cookies)
- [OpenWeatherMap API](https://openweathermap.org/api)
- [JSONPlaceholder — API de test](https://jsonplaceholder.typicode.com/)

---

**Suite du cours :** [12 — Modules JavaScript →](../12-modules/README.md)
