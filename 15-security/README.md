# 15 — Sécurité Web

> **Niveau :** Avancé  
> **Durée estimée :** 2 heures

---

## 1. XSS — Cross-Site Scripting

XSS est l'une des vulnérabilités web les plus courantes. Elle permet à un attaquant d'injecter du code JavaScript malveillant dans une page web.

```javascript
// ══════════════════════════════════════════════════
// Types d'XSS
// ══════════════════════════════════════════════════

// 1. XSS Réfléchi — via l'URL
// URL malveillante : https://site.com/search?q=<script>vol_cookies()</script>

// ❌ Code vulnérable
const params = new URLSearchParams(window.location.search);
const query = params.get("q");
document.getElementById("resultats").innerHTML = `Résultats pour : ${query}`;
// Si query = "<script>alert('XSS')</script>", le script s'exécute !

// ✅ Code sécurisé — utiliser textContent
document.getElementById("resultats").textContent = `Résultats pour : ${query}`;

// ══════════════════════════════════════════════════
// Fonctions d'échappement (Escaping)
// ══════════════════════════════════════════════════

// Échapper les caractères HTML dangereux
function echapperHTML(texte) {
    if (typeof texte !== "string") return String(texte);

    return texte
        .replace(/&/g, "&amp;")   // & → &amp;  (en PREMIER !)
        .replace(/</g, "&lt;")    // < → &lt;
        .replace(/>/g, "&gt;")    // > → &gt;
        .replace(/"/g, "&quot;")  // " → &quot;
        .replace(/'/g, "&#039;")  // ' → &#039;
        .replace(/\//g, "&#x2F;"); // / → &#x2F;
}

// Échapper pour les attributs HTML
function echapperAttribut(valeur) {
    return String(valeur)
        .replace(/&/g, "&amp;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;");
}

// Test
const texteAttaquant = '<script>alert("XSS!")</script>';
console.log(echapperHTML(texteAttaquant));
// "&lt;script&gt;alert(&quot;XSS!&quot;)&lt;&#x2F;script&gt;"
// Affiché comme texte, jamais exécuté !

// ══════════════════════════════════════════════════
// Règles fondamentales contre le XSS
// ══════════════════════════════════════════════════

// ✅ Règle 1 : Préférer textContent à innerHTML pour le contenu utilisateur
function afficherCommentaire(commentaire) {
    const div = document.createElement("div");
    div.className = "commentaire";

    // ❌ Dangereux si commentaire contient du HTML malveillant
    // div.innerHTML = commentaire.texte;

    // ✅ Sûr — jamais interprété comme HTML
    const p = document.createElement("p");
    p.textContent = commentaire.texte;

    const auteur = document.createElement("strong");
    auteur.textContent = commentaire.auteur;

    div.appendChild(auteur);
    div.appendChild(p);
    return div;
}

// ✅ Règle 2 : Valider et assainir côté serveur ET côté client
function validerEntree(valeur, options = {}) {
    const { maxLen = 1000, pattern = null, autorise = null } = options;

    if (typeof valeur !== "string") return { valide: false, erreur: "Type invalide" };
    if (valeur.length > maxLen) return { valide: false, erreur: `Trop long (max ${maxLen} car.)` };
    if (pattern && !pattern.test(valeur)) return { valide: false, erreur: "Format invalide" };

    // Caractères dangereux
    const dangereuxHtml = /<script|javascript:|on\w+\s*=/gi;
    if (dangereuxHtml.test(valeur)) return { valide: false, erreur: "Contenu non autorisé" };

    return { valide: true, valeur: valeur.trim() };
}

// ✅ Règle 3 : Content Security Policy (CSP)
// Dans vos en-têtes HTTP (configuration serveur) :
// Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.trusted.com;

// Ou via balise meta (moins sécurisée mais pratique)
// <meta http-equiv="Content-Security-Policy" content="default-src 'self'">

// ✅ Règle 4 : Utiliser DOMPurify pour assainir le HTML
// (bibliothèque — npm install dompurify)
// import DOMPurify from 'dompurify';
// const htmlSain = DOMPurify.sanitize(htmlBrut);
// element.innerHTML = htmlSain; // Maintenant sûr

// Exemple d'assainisseur minimal maison (pas aussi robuste que DOMPurify)
function assainirHTML(html) {
    const div = document.createElement("div");
    div.textContent = html; // Convertit tout en texte
    return div.innerHTML;   // Récupère l'HTML échappé
}
```

---

## 2. Autres vulnérabilités et bonnes pratiques

```javascript
// ══════════════════════════════════════════════════
// CSRF — Cross-Site Request Forgery
// ══════════════════════════════════════════════════
// Protection : tokens CSRF dans les formulaires

// Générer un token CSRF
function genererTokenCSRF() {
    const tableau = new Uint8Array(32);
    crypto.getRandomValues(tableau);
    return Array.from(tableau).map(b => b.toString(16).padStart(2, "0")).join("");
}

const token = genererTokenCSRF();
sessionStorage.setItem("csrf_token", token);

// Inclure dans les requêtes
async function requeteSecurisee(url, donnees) {
    const token = sessionStorage.getItem("csrf_token");
    return fetch(url, {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
            "X-CSRF-Token": token
        },
        body: JSON.stringify(donnees)
    });
}

// ══════════════════════════════════════════════════
// Stockage sécurisé des données sensibles
// ══════════════════════════════════════════════════

// ❌ Ne JAMAIS stocker cela dans localStorage :
// - Tokens JWT (si XSS, l'attaquant peut les voler)
// - Mots de passe
// - Numéros de carte bancaire
// - Données personnelles sensibles

// ✅ Tokens d'authentification : utiliser des cookies HttpOnly
// HttpOnly = inaccessible par JavaScript = XSS ne peut pas les voler
// Secure = envoyés seulement via HTTPS
// SameSite=Strict = protection CSRF

// ✅ Données non sensibles : localStorage OK
localStorage.setItem("theme", "sombre");           // ✅ OK
localStorage.setItem("langue", "fr");              // ✅ OK
localStorage.setItem("preferences_ui", JSON.stringify({ sidebar: true })); // ✅ OK

// ══════════════════════════════════════════════════
// Injection SQL — côté serveur, mais bonne pratique
// ══════════════════════════════════════════════════
// Toujours utiliser des requêtes paramétrées côté serveur
// Ne jamais construire des requêtes SQL par concaténation

// ❌ Vulnérable (ne jamais faire ça côté serveur)
// db.query(`SELECT * FROM users WHERE email = '${email}'`);

// ✅ Requête paramétrée (le driver échappe automatiquement)
// db.query("SELECT * FROM users WHERE email = ?", [email]);

// ══════════════════════════════════════════════════
// Validation des entrées côté client
// ══════════════════════════════════════════════════

class Validateur {
    static email(v) {
        return { valide: /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v), type: "email" };
    }

    static url(v) {
        try {
            const url = new URL(v);
            const proteges = ["http:", "https:"];
            return { valide: proteges.includes(url.protocol), type: "url" };
        } catch { return { valide: false, type: "url" }; }
    }

    static noSQLInjection(v) {
        const patterns = [/['"`;]/, /--/, /\/\*/, /\bOR\b|\bAND\b|\bDROP\b|\bSELECT\b/i];
        const dangereux = patterns.some(p => p.test(v));
        return { valide: !dangereux, type: "no-sql-injection" };
    }

    static longueur(v, { min = 0, max = Infinity } = {}) {
        const l = v.trim().length;
        return { valide: l >= min && l <= max, longueur: l, type: "longueur" };
    }

    static formulaire(donnees, regles) {
        const erreurs = {};
        for (const [champ, regle] of Object.entries(regles)) {
            const valeur = donnees[champ] || "";
            const erreursDuChamp = [];

            if (regle.requis && !valeur.trim()) {
                erreursDuChamp.push("Ce champ est obligatoire");
            }
            if (regle.email && valeur) {
                const r = this.email(valeur);
                if (!r.valide) erreursDuChamp.push("Email invalide");
            }
            if (regle.minLen && valeur.length < regle.minLen) {
                erreursDuChamp.push(`Minimum ${regle.minLen} caractères`);
            }
            if (regle.maxLen && valeur.length > regle.maxLen) {
                erreursDuChamp.push(`Maximum ${regle.maxLen} caractères`);
            }
            if (regle.pattern && !regle.pattern.test(valeur)) {
                erreursDuChamp.push(regle.messagePattern || "Format invalide");
            }

            if (erreursDuChamp.length > 0) erreurs[champ] = erreursDuChamp;
        }
        return { valide: Object.keys(erreurs).length === 0, erreurs };
    }
}

// Utilisation
const donnees = {
    nom: "Ali",
    email: "ali@example.com",
    motDePasse: "Pass123!",
    site: "https://ali.dev"
};

const { valide, erreurs } = Validateur.formulaire(donnees, {
    nom: { requis: true, minLen: 2, maxLen: 50 },
    email: { requis: true, email: true },
    motDePasse: {
        requis: true,
        minLen: 8,
        pattern: /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[!@#$%])/,
        messagePattern: "Doit contenir majuscule, minuscule, chiffre et symbole"
    },
    site: { requis: false }
});

console.log("Formulaire valide :", valide);
if (!valide) console.log("Erreurs :", erreurs);

// ══════════════════════════════════════════════════
// HTTPS et Mixed Content
// ══════════════════════════════════════════════════

// Vérifier si on est en HTTPS
if (window.location.protocol !== "https:") {
    console.warn("⚠️ Site non sécurisé ! Utilisez HTTPS.");
    // En production, rediriger automatiquement
    // window.location.href = window.location.href.replace("http:", "https:");
}

// Détecter le Mixed Content (ressources HTTP sur page HTTPS)
// Utiliser des URLs relatives ou HTTPS pour toutes les ressources
// ❌ <img src="http://example.com/image.jpg"> (bloqué par le navigateur)
// ✅ <img src="https://example.com/image.jpg">
// ✅ <img src="/images/image.jpg"> (relatif = même protocole)
```

---

## 3. Checklist de sécurité

| Vulnérabilité | Protection |
|---------------|-----------|
| **XSS** | `textContent` plutôt que `innerHTML`, échappement HTML, CSP, DOMPurify |
| **CSRF** | Tokens CSRF, cookies SameSite=Strict |
| **Stockage sensible** | Cookies HttpOnly+Secure pour les tokens auth |
| **Injection** | Validation côté client ET serveur, requêtes paramétrées |
| **HTTPS** | Certificat SSL, redirection HTTP→HTTPS, HSTS |
| **Dépendances** | `npm audit`, mises à jour régulières |
| **Informations sensibles** | Ne jamais mettre de secrets dans le code JS côté client |

---

## 📚 Ressources

- [MDN — Sécurité Web](https://developer.mozilla.org/fr/docs/Web/Security)
- [OWASP — Top 10](https://owasp.org/www-project-top-ten/)
- [MDN — Content Security Policy](https://developer.mozilla.org/fr/docs/Web/HTTP/CSP)
- [DOMPurify](https://github.com/cure53/DOMPurify)

---

**Suite du cours :** [16 — JavaScript côté serveur →](../16-nodejs/README.md)
