# 09 — Gestion des Événements

> **Niveau :** Intermédiaire  
> **Durée estimée :** 3 heures  
> **Prérequis :** Section 08

---

## 1. addEventListener — La méthode moderne

```javascript
// Syntaxe
// element.addEventListener(typeEvenement, gestionnaire, options)

const bouton = document.querySelector("#mon-bouton");

// Méthode recommandée : addEventListener
bouton.addEventListener("click", function(event) {
    console.log("Bouton cliqué !");
    console.log("Élément :", event.target);     // L'élément qui a déclenché l'événement
    console.log("Type :", event.type);           // "click"
    console.log("Position :", event.clientX, event.clientY); // Coordonnées
});

// Avec arrow function
bouton.addEventListener("click", (e) => {
    console.log("Clic avec arrow function");
});

// Supprimer un gestionnaire (il faut garder une référence à la fonction)
function handleClick(e) {
    console.log("Clic !");
}

bouton.addEventListener("click", handleClick);
bouton.removeEventListener("click", handleClick); // Supprimer

// Options
bouton.addEventListener("click", handleClick, {
    once: true,    // Exécuter une seule fois puis supprimer automatiquement
    capture: true, // Utiliser la phase de capture (voir propagation)
    passive: true  // Ne jamais appeler preventDefault (améliore les performances)
});
```

---

## 2. Événements souris

```javascript
const zone = document.querySelector("#zone-interaction");

// Clic simple
zone.addEventListener("click", (e) => {
    console.log(`Clic à (${e.clientX}, ${e.clientY})`);
    // clientX/Y : coordonnées par rapport à la fenêtre
    // offsetX/Y : coordonnées par rapport à l'élément
    // pageX/Y : coordonnées par rapport au document entier
});

// Double clic
zone.addEventListener("dblclick", (e) => {
    console.log("Double clic !");
});

// Bouton droit (menu contextuel)
zone.addEventListener("contextmenu", (e) => {
    e.preventDefault(); // Empêcher le menu contextuel natif
    afficherMenuPersonnalise(e.clientX, e.clientY);
});

// Survol
zone.addEventListener("mouseenter", (e) => {
    zone.style.backgroundColor = "#e8f4fd";
    console.log("Souris entrée dans la zone");
});

zone.addEventListener("mouseleave", (e) => {
    zone.style.backgroundColor = "";
    console.log("Souris quittée la zone");
});

zone.addEventListener("mousemove", (e) => {
    // Attention : peut déclencher des centaines de fois par seconde !
    // Utiliser debounce ou throttle si nécessaire
    const curseur = document.querySelector("#curseur-info");
    if (curseur) curseur.textContent = `X: ${e.offsetX}, Y: ${e.offsetY}`;
});

// Pression et relâchement des boutons
zone.addEventListener("mousedown", (e) => {
    console.log(`Bouton ${e.button} enfoncé`); // 0=gauche, 1=molette, 2=droit
});

zone.addEventListener("mouseup", (e) => {
    console.log("Bouton relâché");
});

// Exemple complet : Drag personnalisé
function creerDraggable(element) {
    let drag = false;
    let startX, startY, origLeft, origTop;

    element.style.position = "absolute";
    element.style.cursor = "grab";

    element.addEventListener("mousedown", (e) => {
        drag = true;
        startX = e.clientX;
        startY = e.clientY;
        origLeft = parseInt(element.style.left || 0);
        origTop = parseInt(element.style.top || 0);
        element.style.cursor = "grabbing";
        e.preventDefault();
    });

    document.addEventListener("mousemove", (e) => {
        if (!drag) return;
        const dx = e.clientX - startX;
        const dy = e.clientY - startY;
        element.style.left = (origLeft + dx) + "px";
        element.style.top = (origTop + dy) + "px";
    });

    document.addEventListener("mouseup", () => {
        drag = false;
        element.style.cursor = "grab";
    });
}

const draggable = document.querySelector(".draggable");
if (draggable) creerDraggable(draggable);
```

---

## 3. Événements clavier

```javascript
const champ = document.querySelector("#champ-texte");

// keydown : déclenché quand une touche est enfoncée (répétition si maintenu)
document.addEventListener("keydown", (e) => {
    console.log("Touche enfoncée :", e.key);    // "Enter", "a", "ArrowLeft"...
    console.log("Code :", e.code);              // "Enter", "KeyA", "ArrowLeft"
    console.log("Modificateurs :", {
        ctrl: e.ctrlKey,
        shift: e.shiftKey,
        alt: e.altKey,
        meta: e.metaKey // Cmd sur Mac, Windows sur Windows
    });
});

// keyup : déclenché quand une touche est relâchée
champ.addEventListener("keyup", (e) => {
    console.log("Relâchée :", e.key);
});

// Raccourcis clavier
document.addEventListener("keydown", (e) => {
    // Ctrl+S : sauvegarder
    if (e.ctrlKey && e.key === "s") {
        e.preventDefault(); // Empêcher le "Enregistrer" du navigateur
        console.log("💾 Sauvegarde...");
        sauvegarder();
    }

    // Ctrl+Z : annuler
    if (e.ctrlKey && e.key === "z") {
        e.preventDefault();
        annuler();
    }

    // Echap : fermer les modales
    if (e.key === "Escape") {
        fermerModale();
    }

    // Flèches : navigation
    if (e.key === "ArrowUp")    naviguer("haut");
    if (e.key === "ArrowDown")  naviguer("bas");
    if (e.key === "ArrowLeft")  naviguer("gauche");
    if (e.key === "ArrowRight") naviguer("droite");
});

// Validation en temps réel
const inputEmail = document.querySelector("#email");
const feedback = document.querySelector("#email-feedback");

inputEmail.addEventListener("input", (e) => {
    const valeur = e.target.value;
    const emailValide = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(valeur);

    if (valeur.length === 0) {
        feedback.textContent = "";
        inputEmail.style.borderColor = "";
    } else if (emailValide) {
        feedback.textContent = "✅ Email valide";
        feedback.style.color = "green";
        inputEmail.style.borderColor = "green";
    } else {
        feedback.textContent = "❌ Format invalide";
        feedback.style.color = "red";
        inputEmail.style.borderColor = "red";
    }
});
```

---

## 4. Propagation des événements

```javascript
// ══════════════════════════════════════════════════
// Les événements se propagent en 3 phases :
//
// Phase de CAPTURE : document → ancêtres → cible
// Phase CIBLE : sur l'élément qui a déclenché
// Phase de BOUILLONNEMENT : cible → ancêtres → document (par défaut)
// ══════════════════════════════════════════════════

// HTML : <div id="exterieur"><div id="milieu"><button id="interieur">Clic</button></div></div>

const exterieur = document.querySelector("#exterieur");
const milieu = document.querySelector("#milieu");
const interieur = document.querySelector("#interieur");

// Phase de bouillonnement (défaut : capture = false)
exterieur.addEventListener("click", () => console.log("Extérieur (bulle)"), false);
milieu.addEventListener("click", () => console.log("Milieu (bulle)"), false);
interieur.addEventListener("click", () => console.log("Intérieur (bulle)"), false);

// Ordre quand on clique sur intérieur :
// 1. "Intérieur (bulle)"
// 2. "Milieu (bulle)"
// 3. "Extérieur (bulle)"

// Phase de capture (capture = true)
exterieur.addEventListener("click", () => console.log("Extérieur (capture)"), true);
milieu.addEventListener("click", () => console.log("Milieu (capture)"), true);
interieur.addEventListener("click", () => console.log("Intérieur (capture)"), true);

// Ordre complet avec capture ET bulle :
// 1. "Extérieur (capture)"
// 2. "Milieu (capture)"
// 3. "Intérieur (capture)"  ← Phase cible
// 4. "Intérieur (bulle)"    ← Phase cible
// 5. "Milieu (bulle)"
// 6. "Extérieur (bulle)"

// ── stopPropagation : arrêter la propagation ─────
milieu.addEventListener("click", (e) => {
    e.stopPropagation(); // L'événement ne remontera pas vers extérieur
    console.log("Milieu — propagation stoppée");
});

// ── preventDefault : empêcher le comportement par défaut ────────
const formulaire = document.querySelector("form");
formulaire.addEventListener("submit", (e) => {
    e.preventDefault(); // Empêcher l'envoi et le rechargement de page
    console.log("Formulaire intercepté — traitement personnalisé");
    validerEtEnvoyer();
});

const lienAvecHash = document.querySelector('a[href="#"]');
lienAvecHash.addEventListener("click", (e) => {
    e.preventDefault(); // Empêcher le scroll vers le haut
});

// ══════════════════════════════════════════════════
// Délégation d'événements — pattern TRÈS important
// ══════════════════════════════════════════════════
// Au lieu d'attacher un listener sur CHAQUE élément,
// on en attache UN SEUL sur l'élément parent

// ❌ Mauvaise approche : N listeners
const boutons = document.querySelectorAll(".btn-liste");
boutons.forEach(btn => {
    btn.addEventListener("click", function() {
        // Chaque bouton a son propre listener — mauvais pour la mémoire
    });
});

// ✅ Bonne approche : délégation (1 seul listener)
const listeParente = document.querySelector("#liste-parente");

listeParente.addEventListener("click", (e) => {
    // Identifier quel bouton a été cliqué
    const btnSupprimer = e.target.closest("[data-action='supprimer']");
    const btnEditer = e.target.closest("[data-action='editer']");

    if (btnSupprimer) {
        const id = btnSupprimer.dataset.id;
        console.log(`Supprimer item ${id}`);
        btnSupprimer.closest("li").remove();
    }

    if (btnEditer) {
        const id = btnEditer.dataset.id;
        console.log(`Éditer item ${id}`);
    }
});

// Avantages de la délégation :
// ✅ Fonctionne avec les éléments ajoutés dynamiquement
// ✅ Moins de consommation mémoire
// ✅ Code plus simple
```

---

## 5. Événements de formulaires

```javascript
const form = document.querySelector("#mon-form");
const inputNom = document.querySelector("#nom");
const inputMail = document.querySelector("#email");
const selectPays = document.querySelector("#pays");
const checkNewsletter = document.querySelector("#newsletter");

// focus / blur : champ actif / inactif
inputNom.addEventListener("focus", () => {
    inputNom.parentElement.classList.add("active");
});
inputNom.addEventListener("blur", () => {
    inputNom.parentElement.classList.remove("active");
    validerChamp(inputNom);
});

// input : chaque modification du contenu
inputNom.addEventListener("input", (e) => {
    const valeur = e.target.value;
    const compteur = document.querySelector("#compteur-nom");
    if (compteur) compteur.textContent = `${valeur.length}/50 caractères`;
});

// change : après modification et perte de focus
selectPays.addEventListener("change", (e) => {
    const pays = e.target.value;
    console.log("Pays sélectionné :", pays);
    afficherInfosPays(pays);
});

checkNewsletter.addEventListener("change", (e) => {
    console.log("Newsletter :", e.target.checked ? "activée" : "désactivée");
});

// submit : soumission du formulaire
form.addEventListener("submit", async (e) => {
    e.preventDefault();

    const donnees = {
        nom: inputNom.value.trim(),
        email: inputMail.value.trim(),
        pays: selectPays.value,
        newsletter: checkNewsletter.checked
    };

    const erreurs = validerFormulaire(donnees);
    if (erreurs.length > 0) {
        afficherErreurs(erreurs);
        return;
    }

    try {
        await envoyerFormulaire(donnees);
        afficherSucces("Formulaire envoyé avec succès !");
        form.reset();
    } catch (erreur) {
        afficherErreur("Une erreur s'est produite. Réessayez.");
    }
});

// reset
form.addEventListener("reset", () => {
    console.log("Formulaire réinitialisé");
    document.querySelectorAll(".erreur").forEach(e => e.remove());
});

function validerFormulaire(donnees) {
    const erreurs = [];
    if (!donnees.nom || donnees.nom.length < 2) erreurs.push("Nom trop court (min 2 car.)");
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(donnees.email)) erreurs.push("Email invalide");
    if (!donnees.pays) erreurs.push("Veuillez sélectionner un pays");
    return erreurs;
}
```

---

## 6. Débounce et Throttle

```javascript
// Debounce : n'exécuter la fonction qu'APRÈS X ms sans nouvel appel
// Utile pour : recherche en direct, validation, resize...
function debounce(fn, delai) {
    let timer;
    return function(...args) {
        clearTimeout(timer);
        timer = setTimeout(() => fn.apply(this, args), delai);
    };
}

const rechercheInput = document.querySelector("#recherche");
const effectuerRecherche = debounce(async (terme) => {
    if (!terme) return;
    console.log(`🔍 Recherche : "${terme}"`);
    // const resultats = await fetch(`/api/recherche?q=${terme}`).then(r => r.json());
}, 400); // Attendre 400ms après le dernier keystroke

rechercheInput.addEventListener("input", (e) => {
    effectuerRecherche(e.target.value);
});

// Throttle : n'exécuter la fonction qu'UNE FOIS par X ms maximum
// Utile pour : scroll, mousemove, resize...
function throttle(fn, limite) {
    let enAttente = false;
    return function(...args) {
        if (!enAttente) {
            fn.apply(this, args);
            enAttente = true;
            setTimeout(() => { enAttente = false; }, limite);
        }
    };
}

const trackerScroll = throttle(() => {
    const pct = Math.round((window.scrollY / (document.body.scrollHeight - window.innerHeight)) * 100);
    const barre = document.querySelector("#barre-progression");
    if (barre) barre.style.width = `${pct}%`;
}, 100); // Maximum 10 fois par seconde

window.addEventListener("scroll", trackerScroll);
```

---

## 7. Exercice pratique — Jeu de mémoire

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Jeu de mémoire</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body { font-family: Arial, sans-serif; background: #1a1a2e; color: white; display: flex; flex-direction: column; align-items: center; padding: 20px; min-height: 100vh; }
        h1 { margin: 20px 0; font-size: 2em; color: #e0d7ff; }
        #stats { display: flex; gap: 30px; margin-bottom: 20px; }
        .stat { background: #16213e; padding: 10px 20px; border-radius: 10px; text-align: center; }
        .stat span { display: block; font-size: 1.5em; font-weight: bold; color: #a29bfe; }
        #grille { display: grid; grid-template-columns: repeat(4, 80px); gap: 10px; }
        .carte { width: 80px; height: 80px; background: #16213e; border-radius: 10px; cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 2em; user-select: none; transition: transform 0.15s; border: 2px solid #0f3460; }
        .carte:hover { border-color: #a29bfe; transform: scale(1.05); }
        .carte.retournee { background: #0f3460; border-color: #a29bfe; }
        .carte.trouvee { background: #2d5a27; border-color: #6bcb77; cursor: default; }
        .carte.erreur { background: #5a2727; border-color: #e74c3c; }
        button#rejouer { margin-top: 25px; padding: 12px 30px; background: #a29bfe; border: none; border-radius: 8px; color: #1a1a2e; font-size: 1em; font-weight: bold; cursor: pointer; }
        button#rejouer:hover { background: #7c73e6; }
        #message { margin-top: 15px; font-size: 1.3em; color: #ffd32a; min-height: 30px; }
    </style>
</head>
<body>
<h1>🧠 Jeu de Mémoire</h1>
<div id="stats">
    <div class="stat">Coups<span id="coups">0</span></div>
    <div class="stat">Paires<span id="paires">0/8</span></div>
    <div class="stat">Temps<span id="temps">0s</span></div>
</div>
<div id="grille"></div>
<p id="message"></p>
<button id="rejouer">🔄 Nouvelle partie</button>

<script>
    const EMOJIS = ["🎮","🎨","🎵","🎯","🏆","🌟","🔥","💎"];
    let cartes, retournees, trouvees, coups, debut, timerInterval;

    function melanger(tableau) {
        return [...tableau].sort(() => Math.random() - 0.5);
    }

    function initialiser() {
        clearInterval(timerInterval);
        coups = 0;
        retournees = [];
        trouvees = new Set();
        debut = null;

        document.getElementById("coups").textContent = "0";
        document.getElementById("paires").textContent = "0/8";
        document.getElementById("temps").textContent = "0s";
        document.getElementById("message").textContent = "";

        const pairs = [...EMOJIS, ...EMOJIS];
        const grille = document.getElementById("grille");
        grille.innerHTML = "";

        cartes = melanger(pairs).map((emoji, index) => {
            const div = document.createElement("div");
            div.className = "carte";
            div.dataset.index = index;
            div.dataset.emoji = emoji;
            div.addEventListener("click", () => cliquerCarte(div));
            grille.appendChild(div);
            return div;
        });
    }

    function cliquerCarte(carte) {
        if (retournees.length >= 2) return;
        if (retournees.includes(carte)) return;
        if (trouvees.has(parseInt(carte.dataset.index))) return;

        if (!debut) {
            debut = Date.now();
            timerInterval = setInterval(() => {
                const s = Math.floor((Date.now() - debut) / 1000);
                document.getElementById("temps").textContent = s + "s";
            }, 1000);
        }

        carte.textContent = carte.dataset.emoji;
        carte.classList.add("retournee");
        retournees.push(carte);

        if (retournees.length === 2) {
            coups++;
            document.getElementById("coups").textContent = coups;
            verifierPaire();
        }
    }

    function verifierPaire() {
        const [c1, c2] = retournees;
        const match = c1.dataset.emoji === c2.dataset.emoji;

        if (match) {
            trouvees.add(parseInt(c1.dataset.index));
            trouvees.add(parseInt(c2.dataset.index));
            [c1, c2].forEach(c => {
                c.classList.remove("retournee");
                c.classList.add("trouvee");
            });
            retournees = [];
            const paires = trouvees.size / 2;
            document.getElementById("paires").textContent = `${paires}/8`;
            if (paires === 8) victoire();
        } else {
            [c1, c2].forEach(c => c.classList.add("erreur"));
            setTimeout(() => {
                [c1, c2].forEach(c => {
                    c.textContent = "";
                    c.classList.remove("retournee", "erreur");
                });
                retournees = [];
            }, 900);
        }
    }

    function victoire() {
        clearInterval(timerInterval);
        const temps = Math.floor((Date.now() - debut) / 1000);
        document.getElementById("message").textContent =
            `🎉 Bravo ! Terminé en ${coups} coups et ${temps} secondes !`;
    }

    document.getElementById("rejouer").addEventListener("click", initialiser);
    initialiser();
</script>
</body>
</html>
```

---

## 📚 Ressources

- [MDN — addEventListener](https://developer.mozilla.org/fr/docs/Web/API/EventTarget/addEventListener)
- [MDN — Référence des événements](https://developer.mozilla.org/fr/docs/Web/Events)
- [MDN — Event](https://developer.mozilla.org/fr/docs/Web/API/Event)
- [JavaScript.info — Événements](https://fr.javascript.info/events)
- [JavaScript.info — Délégation d'événements](https://fr.javascript.info/event-delegation)

---

**Suite du cours :** [10 — Programmation Asynchrone →](../10-async/README.md)
