# 08 — Manipulation du DOM

> **Niveau :** Intermédiaire  
> **Durée estimée :** 4 heures  
> **Prérequis :** Sections 03, 04, 05

---

## Table des matières

1. [Structure du DOM](#1-structure-du-dom)
2. [Sélection d'éléments](#2-sélection-déléments)
3. [Modifier le contenu et les attributs](#3-modifier-le-contenu-et-les-attributs)
4. [Manipulation des styles et classes](#4-manipulation-des-styles-et-classes)
5. [Créer, insérer et supprimer des éléments](#5-créer-insérer-et-supprimer-des-éléments)
6. [Navigation dans le DOM (Traversal)](#6-navigation-dans-le-dom-traversal)
7. [Exercices pratiques](#7-exercices-pratiques)

---

## 1. Structure du DOM

### Qu'est-ce que le DOM ?

Le **DOM** (Document Object Model) est une **représentation en arbre** de votre page HTML. JavaScript peut lire et modifier cette structure pour rendre les pages web dynamiques et interactives.

Imaginez votre page HTML comme un arbre généalogique :
- Chaque balise HTML est un **nœud** (node)
- Les balises imbriquées sont des **enfants**
- La balise parente est le **parent**
- Les balises au même niveau sont des **frères** (siblings)

```
Document
└── <html>
    ├── <head>
    │   ├── <title> → "Ma Page"
    │   └── <link> → CSS externe
    └── <body>
        ├── <header>
        │   └── <h1> → "Bienvenue"
        ├── <main>
        │   ├── <p> → "Premier paragraphe"
        │   └── <ul>
        │       ├── <li> → "Item 1"
        │       └── <li> → "Item 2"
        └── <footer>
            └── <p> → "Copyright 2024"
```

JavaScript accède à cet arbre via l'objet global **`document`** :

```javascript
// L'objet document est le point d'entrée du DOM
console.log(document);               // Tout le document HTML
console.log(document.documentElement); // L'élément <html>
console.log(document.head);           // L'élément <head>
console.log(document.body);           // L'élément <body>
console.log(document.title);          // Le titre de la page
console.log(document.URL);            // L'URL actuelle

// Modifier des propriétés globales
document.title = "Nouveau titre de page"; // Modifie l'onglet du navigateur
```

---

## 2. Sélection d'éléments

### querySelector et querySelectorAll (méthodes modernes — recommandées)

```javascript
// querySelector : retourne LE PREMIER élément correspondant (ou null)
// Utilise les sélecteurs CSS — très puissant !

// Par balise HTML
const titre = document.querySelector("h1");
const premierParagraphe = document.querySelector("p");
const premierLi = document.querySelector("li");

// Par ID (équivalent à #mon-id en CSS)
const monElement = document.querySelector("#mon-id");
const header = document.querySelector("#header");

// Par classe
const carteActive = document.querySelector(".active");
const premierBouton = document.querySelector(".btn");

// Par attribut
const inputEmail = document.querySelector('input[type="email"]');
const linkExterne = document.querySelector('a[target="_blank"]');
const dataElement = document.querySelector('[data-user-id="42"]');

// Sélecteurs CSS avancés
const premierEnfant = document.querySelector("ul li:first-child");
const dernierEnfant = document.querySelector("ul li:last-child");
const troisieme = document.querySelector("ul li:nth-child(3)");
const inputNonDisabled = document.querySelector("input:not([disabled])");
const btnDansSidebar = document.querySelector(".sidebar button.primary");

console.log(titre);            // <h1>...</h1> ou null
console.log(titre?.textContent); // Texte du h1 (avec optional chaining)

// querySelectorAll : retourne TOUS les éléments correspondants (NodeList)
const tousLiensExterne = document.querySelectorAll('a[target="_blank"]');
const toutesCases = document.querySelectorAll('input[type="checkbox"]');
const tousParas = document.querySelectorAll("p");
const tousItems = document.querySelectorAll(".item");

// NodeList n'est pas un vrai tableau mais est itérable
tousParas.forEach((para, index) => {
    console.log(`Paragraphe ${index + 1} :`, para.textContent.slice(0, 50));
});

// Convertir en tableau pour accéder à map, filter, reduce...
const tableauParas = Array.from(tousParas);
// ou avec spread :
const tableauParas2 = [...tousParas];

const textes = tableauParas.map(p => p.textContent);
const longs = tableauParas.filter(p => p.textContent.length > 100);

// Compter les éléments
console.log(`Nombre de paragraphes : ${tousParas.length}`);
```

### Méthodes classiques

```javascript
// getElementById — très rapide, uniquement par ID
const app = document.getElementById("app");
// Retourne null si non trouvé (pas une erreur)

// getElementsByClassName — HTMLCollection (live)
const boutons = document.getElementsByClassName("btn");
// ⚠️ HTMLCollection est "live" : se met à jour si le DOM change

// getElementsByTagName — HTMLCollection
const toutes_images = document.getElementsByTagName("img");

// Comparaison querySelector vs getElementById
// getElementById est légèrement plus rapide
// querySelector est plus flexible (n'importe quel sélecteur CSS)
// Pour un ID simple : getElementById ; Pour des sélecteurs complexes : querySelector
```

### Recherche contextualisée

```javascript
// Rechercher À L'INTÉRIEUR d'un élément
const navigation = document.querySelector("nav");
if (navigation) {
    // Chercher seulement dans la navigation
    const liensNav = navigation.querySelectorAll("a");
    const premierLienNav = navigation.querySelector("a.active");

    liensNav.forEach(lien => {
        console.log(lien.href, lien.textContent);
    });
}

// Vérifier si un élément correspond à un sélecteur
const element = document.querySelector("div");
console.log(element.matches(".active"));     // true ou false
console.log(element.matches("div.container")); // true ou false

// Trouver l'ancêtre le plus proche correspondant à un sélecteur
const bouton = document.querySelector("button");
const formeParente = bouton.closest("form");     // Ancêtre <form>
const sectionParente = bouton.closest("section"); // Ancêtre <section>
```

---

## 3. Modifier le contenu et les attributs

### Contenu textuel et HTML

```javascript
const element = document.querySelector("#ma-boite");

// ── textContent : Texte brut ───────────────────────────────────
// ✅ SÛUR : jamais d'injection HTML (XSS impossible)
element.textContent = "Nouveau texte";
// Si vous mettez du HTML, il sera affiché tel quel (pas interprété)
element.textContent = "<strong>Ce texte</strong> ne sera PAS en gras";
// Affiché : "<strong>Ce texte</strong> ne sera PAS en gras"

// Lire le texte (inclut le texte des enfants)
console.log(element.textContent);

// ── innerHTML : HTML interprété ───────────────────────────────
// ⚠️ RISQUE XSS si le contenu vient de l'utilisateur !
element.innerHTML = "<strong>Texte en gras</strong> et <em>italique</em>";

// ✅ Bon usage (HTML fixe, contrôlé par vous)
function afficherUtilisateur(utilisateur) {
    // ✅ Vous contrôlez le HTML — sûr
    element.innerHTML = `
        <div class="carte">
            <h3>${utilisateur.nom}</h3>
            <p>${utilisateur.email}</p>
        </div>
    `;
}

// ❌ Mauvais usage (données non fiables de l'utilisateur)
const commentaireUtilisateur = `<script>alert('XSS!')</script>`; // Danger !
// element.innerHTML = commentaireUtilisateur; // Ne jamais faire ça !
// ✅ Utiliser textContent à la place
element.textContent = commentaireUtilisateur; // Affiché tel quel, sûr

// ── innerText : Texte visible ──────────────────────────────────
// Similaire à textContent mais tient compte du CSS
// (ne retourne pas le texte des éléments display:none)
console.log(element.innerText); // Texte visible par l'utilisateur

// ── outerHTML : Inclut l'élément lui-même ─────────────────────
console.log(element.outerHTML); // "<div id="ma-boite">...</div>"
element.outerHTML = "<section>Remplace l'élément entier</section>";
```

### Attributs HTML

```javascript
const image = document.querySelector("img");
const lien = document.querySelector("a");
const champEmail = document.querySelector('input[type="email"]');

// ── Lire des attributs ────────────────────────────────────────
console.log(image.getAttribute("src"));   // "images/photo.jpg"
console.log(image.getAttribute("alt"));   // "Description de l'image"
console.log(lien.getAttribute("href"));   // "https://example.com"

// ── Définir des attributs ─────────────────────────────────────
image.setAttribute("src", "images/nouvelle-photo.jpg");
image.setAttribute("alt", "Nouvelle description");
image.setAttribute("loading", "lazy"); // Attribut moderne

lien.setAttribute("href", "https://nouveau-site.com");
lien.setAttribute("target", "_blank");
lien.setAttribute("rel", "noopener noreferrer"); // Sécurité !

// ── Supprimer un attribut ─────────────────────────────────────
image.removeAttribute("title");
champEmail.removeAttribute("required");

// ── Vérifier l'existence d'un attribut ───────────────────────
console.log(champEmail.hasAttribute("required")); // true ou false
console.log(champEmail.hasAttribute("disabled")); // false

// ── Propriétés directes (plus pratique pour les attributs courants) ──
// Équivalent à setAttribute mais plus direct
champEmail.value = "exemple@email.com";
champEmail.disabled = true;
champEmail.placeholder = "Entrez votre email...";
champEmail.readOnly = false;

const checkbox = document.querySelector('input[type="checkbox"]');
checkbox.checked = true;   // Cocher
checkbox.checked = false;  // Décocher
console.log(checkbox.checked); // true ou false

const select = document.querySelector("select");
select.value = "option2"; // Sélectionner une option par sa valeur

// ── Dataset (attributs data-*) ───────────────────────────────
// HTML : <div id="produit" data-product-id="123" data-category="tech" data-in-stock="true">
const produit = document.querySelector("#produit");

// Lire (data-product-id → productId en camelCase)
console.log(produit.dataset.productId);  // "123"
console.log(produit.dataset.category);  // "tech"
console.log(produit.dataset.inStock);   // "true" (toujours string !)

// Écrire
produit.dataset.price = "99.99";        // Ajoute data-price="99.99"
produit.dataset.productId = "456";      // Modifie data-product-id

// Supprimer
delete produit.dataset.category;

// Parcourir tous les attributs data-*
for (const [cle, valeur] of Object.entries(produit.dataset)) {
    console.log(`${cle}: ${valeur}`);
}
```

---

## 4. Manipulation des styles et classes

### Classes CSS

```javascript
const element = document.querySelector(".ma-carte");

// ══════════════════════════════════════════════════
// classList — L'API moderne pour les classes CSS
// ══════════════════════════════════════════════════

// Ajouter une classe
element.classList.add("active");
element.classList.add("highlight", "selected"); // Plusieurs classes

// Supprimer une classe
element.classList.remove("inactive");
element.classList.remove("old-class", "another-class");

// Toggle : ajoute si absente, supprime si présente
element.classList.toggle("visible");
// Avec condition : forcer l'état
element.classList.toggle("open", true);  // Toujours ajouter
element.classList.toggle("hidden", false); // Toujours supprimer

// Remplacer une classe par une autre
element.classList.replace("ancienne-classe", "nouvelle-classe");

// Vérifier si une classe est présente
const estActif = element.classList.contains("active");
console.log(estActif); // true ou false

// Lister toutes les classes
console.log(element.classList.length);    // Nombre de classes
console.log([...element.classList]);      // ["carte", "active", "visible"]
console.log(element.className);           // "carte active visible" (en chaîne)

// Exemple pratique : menu de navigation
const menuItems = document.querySelectorAll(".menu-item");
const sections = document.querySelectorAll(".section");

menuItems.forEach(item => {
    item.addEventListener("click", function() {
        // Retirer "active" de tous les items
        menuItems.forEach(i => i.classList.remove("active"));
        // Ajouter "active" à l'item cliqué
        this.classList.add("active");

        // Afficher la section correspondante
        const cible = this.dataset.target;
        sections.forEach(s => {
            s.classList.toggle("visible", s.id === cible);
        });
    });
});
```

### Styles CSS inline

```javascript
const boite = document.querySelector(".boite");

// ── Définir des styles individuels ─────────────────────────────
// Propriétés CSS → camelCase en JavaScript
boite.style.color = "white";
boite.style.backgroundColor = "#3498db"; // background-color → backgroundColor
boite.style.fontSize = "18px";           // font-size → fontSize
boite.style.borderRadius = "8px";        // border-radius → borderRadius
boite.style.padding = "20px";
boite.style.margin = "10px auto";
boite.style.width = "300px";
boite.style.maxWidth = "100%";
boite.style.boxShadow = "0 4px 6px rgba(0,0,0,0.1)";

// Afficher/cacher des éléments
boite.style.display = "none";    // Cacher (ne prend plus de place)
boite.style.display = "block";   // Afficher
boite.style.display = "";        // Revenir au défaut CSS
boite.style.visibility = "hidden"; // Cacher mais garder la place
boite.style.opacity = "0";       // Transparent mais prend de la place

// ── Lire les styles calculés (après application du CSS) ────────
// style.xxx ne retourne que les styles INLINE, pas ceux du CSS externe
console.log(boite.style.color); // "white" (si défini inline)
console.log(boite.style.font);  // "" (si défini dans le CSS externe)

// getComputedStyle retourne les styles FINAUX (CSS + inline + héritage)
const stylesCalcules = window.getComputedStyle(boite);
console.log(stylesCalcules.color);           // "rgb(255, 255, 255)"
console.log(stylesCalcules.backgroundColor); // "rgb(52, 152, 219)"
console.log(stylesCalcules.fontSize);        // "18px"
console.log(stylesCalcules.display);         // "block"

// ── Définir plusieurs styles via cssText ───────────────────────
// ⚠️ Remplace TOUS les styles inline existants !
boite.style.cssText = `
    color: white;
    background-color: #e74c3c;
    padding: 15px;
    border-radius: 5px;
`;

// ── Variables CSS (Custom Properties) ─────────────────────────
// Dans le CSS : :root { --couleur-primaire: #3498db; --taille-base: 16px; }

// Modifier une variable CSS globale
document.documentElement.style.setProperty("--couleur-primaire", "#e74c3c");

// Lire une variable CSS
const couleur = getComputedStyle(document.documentElement)
    .getPropertyValue("--couleur-primaire")
    .trim();
console.log(couleur); // "#e74c3c"

// Supprimer une variable CSS
document.documentElement.style.removeProperty("--couleur-primaire");

// ── Dimensions et position ─────────────────────────────────────
const rect = boite.getBoundingClientRect();
console.log(rect.width);   // Largeur en pixels
console.log(rect.height);  // Hauteur en pixels
console.log(rect.top);     // Distance du haut du viewport
console.log(rect.left);    // Distance de la gauche du viewport
console.log(rect.right);   // rect.left + rect.width
console.log(rect.bottom);  // rect.top + rect.height

// Vérifier si un élément est visible dans le viewport
function estVisible(element) {
    const rect = element.getBoundingClientRect();
    return (
        rect.top >= 0 &&
        rect.left >= 0 &&
        rect.bottom <= window.innerHeight &&
        rect.right <= window.innerWidth
    );
}
```

---

## 5. Créer, insérer et supprimer des éléments

```javascript
// ══════════════════════════════════════════════════
// Créer des éléments
// ══════════════════════════════════════════════════

// createElement : créer n'importe quel élément HTML
const paragraph = document.createElement("p");
paragraph.textContent = "Je suis un nouveau paragraphe !";
paragraph.className = "intro";
paragraph.id = "para-1";

const image = document.createElement("img");
image.src = "photo.jpg";
image.alt = "Ma photo";
image.loading = "lazy";

const lien = document.createElement("a");
lien.href = "https://example.com";
lien.textContent = "Cliquez ici";
lien.target = "_blank";
lien.rel = "noopener noreferrer";

// Créer une structure complexe
function creerCarte(titre, contenu, imageSrc) {
    const carte = document.createElement("article");
    carte.className = "carte";

    // innerHTML pour les structures complexes
    carte.innerHTML = `
        <img class="carte-image" src="${imageSrc}" alt="${titre}" loading="lazy">
        <div class="carte-corps">
            <h2 class="carte-titre">${titre}</h2>
            <p class="carte-contenu">${contenu}</p>
            <div class="carte-actions">
                <button class="btn btn-primaire">En savoir plus</button>
                <button class="btn btn-secondaire">Partager</button>
            </div>
        </div>
    `;

    return carte;
}

// ══════════════════════════════════════════════════
// Insérer des éléments dans le DOM
// ══════════════════════════════════════════════════

const conteneur = document.querySelector("#conteneur");

// appendChild : ajouter à la fin des enfants
conteneur.appendChild(paragraph);

// prepend : ajouter au début des enfants (ES6)
conteneur.prepend(image);

// after : insérer juste après l'élément (pas à l'intérieur)
const existant = document.querySelector("#existant");
existant.after(lien); // lien est inséré APRÈS existant dans le DOM

// before : insérer juste avant
existant.before(paragraph);

// insertBefore : méthode classique
conteneur.insertBefore(lien, existant); // Insérer lien avant existant

// insertAdjacentHTML : le plus flexible, 4 positions possibles
const cible = document.querySelector("#cible");

cible.insertAdjacentHTML("beforebegin", "<p>Avant l'élément (frère)</p>");
// ↑ Inséré juste avant <div id="cible">

cible.insertAdjacentHTML("afterbegin", "<p>Premier enfant</p>");
// ↑ Inséré comme premier enfant de #cible

cible.insertAdjacentHTML("beforeend", "<p>Dernier enfant</p>");
// ↑ Inséré comme dernier enfant de #cible

cible.insertAdjacentHTML("afterend", "<p>Après l'élément (frère)</p>");
// ↑ Inséré juste après </div>

// insertAdjacentElement : même chose mais avec un élément existant
cible.insertAdjacentElement("afterend", paragraph);

// ══════════════════════════════════════════════════
// Supprimer des éléments
// ══════════════════════════════════════════════════

// remove() — méthode moderne, simple
const aSupprimer = document.querySelector("#a-supprimer");
if (aSupprimer) aSupprimer.remove();

// removeChild — méthode classique (via le parent)
const parent = document.querySelector("#parent");
const enfant = parent.querySelector(".enfant");
parent.removeChild(enfant);

// Vider complètement un élément
const liste = document.querySelector("#liste");

// Méthode 1 (rapide mais détruit les event listeners)
liste.innerHTML = "";

// Méthode 2 (plus propre, préserve les références)
while (liste.firstChild) {
    liste.removeChild(liste.firstChild);
}

// Méthode 3 (ES6, la plus propre)
liste.replaceChildren(); // Efface tous les enfants

// Remplacer un élément
const ancienElement = document.querySelector("#ancien");
const nouvelElement = document.createElement("div");
nouvelElement.textContent = "Nouvel élément";
ancienElement.replaceWith(nouvelElement);

// ══════════════════════════════════════════════════
// Cloner des éléments
// ══════════════════════════════════════════════════

const modele = document.querySelector(".modele-carte");

// cloneNode(true) : clone profond (avec tous les descendants)
const copie1 = modele.cloneNode(true);
copie1.id = "carte-copie-1";                    // Modifier l'ID pour l'unicité
copie1.querySelector("h2").textContent = "Titre différent";
conteneur.appendChild(copie1);

// cloneNode(false) : clone superficiel (seulement l'élément, sans enfants)
const copieVide = modele.cloneNode(false);
copieVide.id = "carte-vide";
conteneur.appendChild(copieVide);

// ══════════════════════════════════════════════════
// DocumentFragment — Optimisation des insertions multiples
// ══════════════════════════════════════════════════
// Créer de nombreux éléments et les insérer en une seule opération DOM

const donnees = Array.from({ length: 100 }, (_, i) => ({
    id: i + 1,
    nom: `Article ${i + 1}`,
    prix: (Math.random() * 100).toFixed(2)
}));

// ❌ Mauvaise pratique : 100 insertions DOM (lent)
// donnees.forEach(d => {
//     const li = document.createElement("li");
//     li.textContent = d.nom;
//     liste.appendChild(li); // 100 opérations DOM !
// });

// ✅ Bonne pratique : 1 seule insertion avec DocumentFragment
const fragment = document.createDocumentFragment();

donnees.forEach(d => {
    const li = document.createElement("li");
    li.innerHTML = `<span>${d.nom}</span> — <strong>${d.prix}€</strong>`;
    fragment.appendChild(li); // Opération en mémoire (pas sur le DOM)
});

liste.appendChild(fragment); // 1 seule opération DOM !
```

---

## 6. Navigation dans le DOM (Traversal)

```javascript
const element = document.querySelector("#mon-element");

// ══════════════════════════════════════════════════
// Propriétés de navigation
// ══════════════════════════════════════════════════

// ── Parent ────────────────────────────────────────────────────
element.parentNode;     // Nœud parent (peut être Document, Text...)
element.parentElement;  // Élément parent (toujours un Element HTML)

// Naviguer vers le haut
let parent = element.parentElement;
while (parent) {
    console.log(parent.tagName);
    parent = parent.parentElement;
}

// ── Enfants ───────────────────────────────────────────────────
element.childNodes;         // NodeList de TOUS les nœuds (texte, commentaires...)
element.children;           // HTMLCollection d'ÉLÉMENTS seulement (recommandé)
element.firstChild;         // Premier nœud (peut être un TextNode)
element.firstElementChild;  // Premier ÉLÉMENT (recommandé)
element.lastChild;          // Dernier nœud
element.lastElementChild;   // Dernier ÉLÉMENT (recommandé)
element.childElementCount;  // Nombre d'éléments enfants

// Parcourir les enfants
[...element.children].forEach(enfant => {
    console.log(enfant.tagName, enfant.textContent);
});

// ── Frères (Siblings) ─────────────────────────────────────────
element.nextSibling;              // Nœud suivant (peut être TextNode)
element.nextElementSibling;       // Élément suivant (recommandé)
element.previousSibling;          // Nœud précédent
element.previousElementSibling;   // Élément précédent (recommandé)

// Obtenir tous les frères
function obtenirFrères(element) {
    return [...element.parentElement.children].filter(el => el !== element);
}

// Obtenir l'index d'un élément parmi ses frères
function obtenirIndex(element) {
    return [...element.parentElement.children].indexOf(element);
}

// ── Méthodes de recherche ascendante ──────────────────────────
// closest : trouve l'ancêtre le plus proche correspondant au sélecteur
const boutonDansTableau = document.querySelector("table button.supprimer");
const ligne = boutonDansTableau.closest("tr");          // Ligne du tableau
const tableau = boutonDansTableau.closest("table");     // Le tableau entier
const formulaire = boutonDansTableau.closest("form");   // Formulaire parent

if (ligne) {
    // Supprimer la ligne entière quand on clique sur le bouton
    boutonDansTableau.addEventListener("click", () => ligne.remove());
}

// ── Vérifications ─────────────────────────────────────────────
// contains : vérifie si un élément est un descendant
const container = document.querySelector(".container");
const nested = document.querySelector(".nested");
console.log(container.contains(nested));  // true si nested est dans container
console.log(container.contains(container)); // true (un élément se contient lui-même)

// matches : vérifie si l'élément correspond à un sélecteur CSS
element.matches(".active");           // true si a la classe "active"
element.matches("div.card.active");   // true si div avec classes card et active
element.matches(":hover");            // true si la souris est dessus
```

---

## 7. Exercices pratiques

### Exercice 1 — Générateur de liste dynamique

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Exercice DOM — Liste dynamique</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body { font-family: Arial, sans-serif; padding: 20px; background: #f5f5f5; }
        .app { max-width: 600px; margin: 0 auto; }
        h1 { margin-bottom: 20px; color: #2c3e50; }
        .controls { display: flex; gap: 10px; margin-bottom: 20px; flex-wrap: wrap; }
        .controls input { flex: 1; min-width: 200px; padding: 10px; border: 1px solid #ddd; border-radius: 5px; font-size: 15px; }
        .controls button { padding: 10px 15px; background: #3498db; color: white; border: none; border-radius: 5px; cursor: pointer; font-size: 14px; }
        .controls button:hover { background: #2980b9; }
        .controls button.danger { background: #e74c3c; }
        .controls button.danger:hover { background: #c0392b; }
        #liste { list-style: none; }
        .item { display: flex; align-items: center; gap: 10px; padding: 12px 15px; background: white; margin-bottom: 8px; border-radius: 8px; box-shadow: 0 1px 3px rgba(0,0,0,0.1); transition: transform 0.2s; }
        .item:hover { transform: translateX(5px); }
        .item.fait { opacity: 0.5; }
        .item.fait .texte { text-decoration: line-through; }
        .item .texte { flex: 1; font-size: 15px; }
        .item .priorite { padding: 2px 8px; border-radius: 10px; font-size: 12px; font-weight: bold; }
        .priorite-haute { background: #ffe0e0; color: #e74c3c; }
        .priorite-normale { background: #e0f0ff; color: #3498db; }
        .priorite-basse { background: #e0ffe0; color: #27ae60; }
        .item button { padding: 5px 10px; border: none; border-radius: 4px; cursor: pointer; font-size: 12px; }
        .btn-terminer { background: #27ae60; color: white; }
        .btn-supprimer { background: #e74c3c; color: white; }
        #stats { background: white; padding: 15px; border-radius: 8px; margin-top: 15px; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
        .progress { height: 6px; background: #eee; border-radius: 3px; margin-top: 8px; }
        .progress-bar { height: 100%; background: #27ae60; border-radius: 3px; transition: width 0.3s; }
    </style>
</head>
<body>
<div class="app">
    <h1>✅ Gestionnaire de tâches (DOM)</h1>

    <div class="controls">
        <input type="text" id="input-tache" placeholder="Nouvelle tâche...">
        <select id="select-priorite">
            <option value="normale">Normale</option>
            <option value="haute">Haute</option>
            <option value="basse">Basse</option>
        </select>
        <button id="btn-ajouter">+ Ajouter</button>
        <button class="danger" id="btn-tout-supprimer">🗑 Tout supprimer</button>
    </div>

    <ul id="liste"></ul>

    <div id="stats">
        <strong>Statistiques :</strong>
        <span id="texte-stats">Aucune tâche</span>
        <div class="progress">
            <div class="progress-bar" id="progress-bar" style="width:0%"></div>
        </div>
    </div>
</div>

<script>
    // ── État de l'application ──────────────────────────
    let taches = [];
    let prochainId = 1;

    // ── Références DOM ────────────────────────────────
    const inputTache = document.getElementById("input-tache");
    const selectPriorite = document.getElementById("select-priorite");
    const btnAjouter = document.getElementById("btn-ajouter");
    const btnToutSupprimer = document.getElementById("btn-tout-supprimer");
    const liste = document.getElementById("liste");
    const texteStats = document.getElementById("texte-stats");
    const progressBar = document.getElementById("progress-bar");

    // ── Fonctions ─────────────────────────────────────

    function creerElementTache(tache) {
        const li = document.createElement("li");
        li.className = `item ${tache.fait ? "fait" : ""}`;
        li.dataset.id = tache.id;

        li.innerHTML = `
            <span class="texte">${tache.texte}</span>
            <span class="priorite priorite-${tache.priorite}">${tache.priorite}</span>
            <button class="btn-terminer">${tache.fait ? "↩ Réouvrir" : "✓ Terminer"}</button>
            <button class="btn-supprimer">🗑</button>
        `;

        li.querySelector(".btn-terminer").addEventListener("click", () => {
            basculerTache(tache.id);
        });

        li.querySelector(".btn-supprimer").addEventListener("click", () => {
            supprimerTache(tache.id, li);
        });

        return li;
    }

    function ajouterTache() {
        const texte = inputTache.value.trim();
        if (!texte) {
            inputTache.style.borderColor = "#e74c3c";
            setTimeout(() => inputTache.style.borderColor = "", 1500);
            return;
        }

        const tache = {
            id: prochainId++,
            texte,
            priorite: selectPriorite.value,
            fait: false,
            dateCreation: new Date()
        };

        taches.push(tache);
        const li = creerElementTache(tache);

        // Animation d'entrée
        li.style.opacity = "0";
        li.style.transform = "translateX(-20px)";
        liste.prepend(li);

        requestAnimationFrame(() => {
            li.style.transition = "opacity 0.3s, transform 0.3s";
            li.style.opacity = "1";
            li.style.transform = "translateX(0)";
        });

        inputTache.value = "";
        inputTache.focus();
        mettreAJourStats();
    }

    function basculerTache(id) {
        const tache = taches.find(t => t.id === id);
        if (!tache) return;

        tache.fait = !tache.fait;

        const li = liste.querySelector(`[data-id="${id}"]`);
        li.classList.toggle("fait", tache.fait);
        li.querySelector(".btn-terminer").textContent = tache.fait ? "↩ Réouvrir" : "✓ Terminer";

        mettreAJourStats();
    }

    function supprimerTache(id, li) {
        // Animation de sortie
        li.style.transition = "opacity 0.3s, transform 0.3s";
        li.style.opacity = "0";
        li.style.transform = "translateX(30px)";

        setTimeout(() => {
            li.remove();
            taches = taches.filter(t => t.id !== id);
            mettreAJourStats();
        }, 300);
    }

    function mettreAJourStats() {
        const total = taches.length;
        const terminees = taches.filter(t => t.fait).length;

        if (total === 0) {
            texteStats.textContent = "Aucune tâche";
            progressBar.style.width = "0%";
        } else {
            const pct = Math.round((terminees / total) * 100);
            texteStats.textContent = `${terminees}/${total} tâches terminées (${pct}%)`;
            progressBar.style.width = `${pct}%`;
        }
    }

    // ── Événements ────────────────────────────────────
    btnAjouter.addEventListener("click", ajouterTache);
    inputTache.addEventListener("keypress", e => {
        if (e.key === "Enter") ajouterTache();
    });
    btnToutSupprimer.addEventListener("click", () => {
        if (!taches.length) return;
        if (confirm(`Supprimer ${taches.length} tâche(s) ?`)) {
            liste.replaceChildren(); // Vider la liste
            taches = [];
            mettreAJourStats();
        }
    });

    // ── Données initiales ─────────────────────────────
    [
        { texte: "Lire la section DOM du cours", priorite: "haute" },
        { texte: "Faire les exercices pratiques", priorite: "haute" },
        { texte: "Réviser les sélecteurs CSS", priorite: "normale" },
        { texte: "Construire un projet personnel", priorite: "basse" }
    ].forEach(({ texte, priorite }) => {
        inputTache.value = texte;
        selectPriorite.value = priorite;
        ajouterTache();
    });
</script>
</body>
</html>
```

---

## 📚 Ressources

- [MDN — DOM](https://developer.mozilla.org/fr/docs/Web/API/Document_Object_Model)
- [MDN — querySelector](https://developer.mozilla.org/fr/docs/Web/API/Document/querySelector)
- [MDN — classList](https://developer.mozilla.org/fr/docs/Web/API/Element/classList)
- [MDN — createElement](https://developer.mozilla.org/fr/docs/Web/API/Document/createElement)
- [JavaScript.info — Le DOM](https://fr.javascript.info/document)
- [JavaScript.info — Modification du DOM](https://fr.javascript.info/modifying-document)

---

**Suite du cours :** [09 — Gestion des Événements →](../09-events/README.md)
