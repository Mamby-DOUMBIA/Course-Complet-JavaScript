# 📋 Mémo DOM JavaScript

## Sélection

```javascript
getElementById("id")               // Un élément
querySelector(".classe")           // Premier match
querySelectorAll("balise.classe")  // Tous (NodeList)
element.closest(".parent")         // Ancêtre correspondant
element.matches(".sel")            // Vérifie si élément correspond
```

## Contenu

```javascript
el.textContent = "Texte"          // ✅ Sûr (échappe HTML)
el.innerHTML = "<b>HTML</b>"      // ⚠️ Risque XSS si données utilisateur
el.outerHTML                       // Élément lui-même + contenu
el.innerText                       // Texte visible (respecte CSS)
el.value                           // Valeur d'un input/textarea/select
```

## Attributs

```javascript
el.getAttribute("href")            // Lire
el.setAttribute("href", "url")     // Modifier
el.removeAttribute("disabled")     // Supprimer
el.hasAttribute("checked")         // Vérifier (boolean)
el.dataset.monNom                  // data-mon-nom
el.id   el.className   el.href     // Propriétés directes
```

## Classes CSS

```javascript
el.classList.add("active", "open")
el.classList.remove("hidden")
el.classList.toggle("expanded")
el.classList.replace("old", "new")
el.classList.contains("active")    // boolean
```

## Styles

```javascript
el.style.backgroundColor = "#fff"  // camelCase
el.style.cssText = "color:red;font-size:16px"
getComputedStyle(el).color          // Style calculé final
document.documentElement.style.setProperty("--var", "val") // CSS Variable
```

## Navigation dans l'arbre

```javascript
el.parentElement              // Parent HTML
el.children                   // Enfants HTML (HTMLCollection)
el.firstElementChild          // Premier enfant
el.lastElementChild           // Dernier enfant
el.nextElementSibling         // Frère suivant
el.previousElementSibling     // Frère précédent
el.childElementCount          // Nombre d'enfants
```

## Créer / Modifier / Supprimer

```javascript
document.createElement("div")           // Créer
parent.appendChild(el)                  // Ajouter à la fin
parent.prepend(el)                       // Ajouter au début
reference.before(el)                     // Avant la référence
reference.after(el)                      // Après la référence
parent.replaceChild(nouveau, ancien)     // Remplacer
el.remove()                              // Supprimer
el.cloneNode(true)                       // Cloner (deep)

// DocumentFragment (performance)
const frag = document.createDocumentFragment()
// Ajouter au fragment, puis une seule insertion dans le DOM
parent.appendChild(frag)
```

## Événements

```javascript
el.addEventListener("click", handler)
el.addEventListener("click", handler, { once: true, capture: true })
el.removeEventListener("click", handler)
el.dispatchEvent(new CustomEvent("monEvent", { detail: data }))

// L'objet Event
e.target                  // Élément cliqué
e.currentTarget           // Élément écouté
e.type                    // "click", "keydown"...
e.preventDefault()        // Annuler comportement par défaut
e.stopPropagation()       // Arrêter la propagation (bubbling)
e.stopImmediatePropagation() // Arrêter + autres listeners

// Événements souris
e.clientX, e.clientY      // Position dans la fenêtre
e.offsetX, e.offsetY      // Position dans l'élément
e.buttons                 // Boutons de souris pressés

// Événements clavier
e.key, e.code             // Touche pressée
e.ctrlKey, e.shiftKey, e.altKey, e.metaKey

// Événements formulaire
e.target.value            // Valeur du champ
```

## Propriétés de positionnement

```javascript
el.offsetWidth, el.offsetHeight   // Taille avec padding + border
el.clientWidth, el.clientHeight   // Taille avec padding seulement
el.scrollWidth, el.scrollHeight   // Taille avec contenu caché
el.getBoundingClientRect()        // Position dans viewport
{ top, right, bottom, left, width, height }

window.scrollX, window.scrollY   // Scroll de la page
el.scrollTop, el.scrollLeft      // Scroll de l'élément
window.scrollTo({ top: 0, behavior: "smooth" })
el.scrollIntoView({ behavior: "smooth" })
```

## Intersection Observer (performance)

```javascript
const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            // Élément visible dans le viewport
            entry.target.classList.add("visible");
        }
    });
}, { threshold: 0.1 }); // 10% visible

observer.observe(element);
observer.unobserve(element);
```

## Mutation Observer

```javascript
const observer = new MutationObserver((mutations) => {
    mutations.forEach(m => console.log(m.type, m.target));
});

observer.observe(el, {
    childList: true,    // Ajouts/suppressions d'enfants
    subtree: true,      // Inclure les descendants
    attributes: true,   // Changements d'attributs
    characterData: true // Changements de texte
});
```
