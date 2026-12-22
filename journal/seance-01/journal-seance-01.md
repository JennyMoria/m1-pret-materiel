# Journal de la séance 1 : HTML, CSS et Bootstrap

|  |  |
| :---- | :---- |
| **Numéro ETU** |  ETU001532|
| **Nom et prénom** | Jennifer Kanto |
| **Date** | 22/12/2026 |
| **Durée réelle** |  |
| **Dépôt public** | https://github.com/JennyMoria/m1-pret-materiel |
| **Chemin de ce journal** | `journal/seance-01/journal-seance-01.md` |
| **Dernier commit** |  |

---

## 1\. Avant de commencer (3 min)

Auto-évaluation de départ : cochez le niveau perçu, de 1 (jamais fait) à 4 (je pourrais l'enseigner).

| Compétence | 1 | 2 | 3 | 4 |
| :---- | :---- | :---- | :---- | :---- |
| Structure d'une page HTML | ☐ | ☒ | ☐ | ☐ |
| Formulaire HTML | ☐ | ☒ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☒ | ☐ | ☐ |
| Grille Bootstrap | ☒ | ☐ | ☐ | ☐ |
| Tests responsive | ☒ | ☐ | ☐ | ☐ |

---

## 2\. Journal des étapes

Une ligne par étape, remplie pendant le travail.

| Heure | Partie | Actions réalisées | Difficulté rencontrée | Solution trouvée |
| :---- | :---- | :---- | :---- | :---- |
| 11:22 | 1 | J'ai complété le fichier `liste.html` à partir du squelette fourni, puis j'ai ajouté trois équipements pour en avoir quatre au total | J'ai eu du mal à choisir les balises pour l'en-tête, le menu et le contenu principal. Le validateur du W3C était aussi indisponible (erreur 503) | Avec les explications de l'IA, j'ai compris le rôle des balises `header`, `nav` et `main`. |
|  | 2 | J'ai créé `formulaire.html` avec la même structure que la page liste et ajouter les equipements dans la liste. |Je confondais `id` et `name`, car ils ont souvent le même mot.  |J'ai compris que `id` sert à la page, et que `name` sert à envoyer la donnée au serveur. |
|  | 3 | J'ai ajouté Bootstrap 5.3.3 à mes deux pages. J'ai ensuite mis en place un menu repliable, des pastilles de couleur pour les états, des boutons « Voir », un formulaire avec les deux dates côte à côte et un pied de page. |Je n'arrivais pas à rendre le texte du pied de page plus discret ni à mettre les deux dates côte à côte. J'ai cherché dans Bootstrap, mais je n'ai pas trouvé.  | J'ai demandé à l'IA comment faire et où le trouver dans la documentation de Bootstrap  |
|  | 4 |  |  |  |
|  | 5 |  |  |  |
|  | 6 |  |  |  |

### Questions posées par le TP

**Partie 1 : à quoi sert `meta viewport` ? Pourquoi séparer `thead` et `tbody` ?**

> Réponse :  meta viewport indique au navigateur mobile d'utiliser la largeur réelle de l'écran. Sans cette balise, le téléphone affiche la page comme sur un ordinateur, puis la réduit : tout devient minuscule. Pour thead et tbody, thead est le titre d'une column de tabelau qu'on crée et tboby sont contenue.

**Partie 2 : quelle différence entre `id` et `name` ? Laquelle servira à PHP ?**

> Réponse : id sers à reconaitre une case dans la page. Name permets de savoir le nom de ce que j'ai envoyer. Php n'utilise que name car il ne voit pas les pages mais seulement ce que le serveur l'envoie.

**Partie 4 : à quelle largeur la navigation se replie-t-elle ? Quelle classe commande ce seuil ?**

> Réponse : La navigation se replie en dessous de 992px. C'est la classe navbar-expand-lg qui commande ce seuile car lg correspond à 992px

---

## 3\. Journal IA

Un bloc par échange. Si aucune IA n'est utilisée, écrivez « aucun usage » et passez à la section suivante.

### Échange n° 1

- **Partie / niveau** :  partie 1, niveau 1
- **Essai seul avant le prompt** (durée, résultat) :  10 min. J'ai complété le squelette et ajouté les équipements, mais je n'étais pas sûre de mes balises.
- **Prompt envoyé** :   « Voilà ce que j'ai fait après 10 min, donne-moi des phrases courtes mais avec du sens. » (avec mon code de `liste.html`)
- **Réponse retenue** (résumé) :   utiliser `header`, `nav` et `main`, et faire pointer les liens « Voir » vers `detail.html`.
- **Réponse rejetée ou modifiée**, avec la raison :   les phrases trop courtes, car je ne les comprenais pas. J'ai demandé plus d'explications.
- **Vérification effectuée** (documentation, test dans le navigateur, validateur) :  page ouverte dans le navigateur. Le validateur du W3C était indisponible (erreur 503).
- **Apprentissage** (une phrase, avec vos mots) : les balises `header`, `nav` et `main` indiquent le rôle de chaque partie de la page.

### Échange n° 2

- **Partie / niveau** : partie 2, niveau 1
- **Essai seul avant le prompt** : 15 min. J'ai proposé ma propre réponse sur `id` et `name`.
- **Prompt envoyé** : « Quelle différence entre id et name ? Laquelle servira à PHP ? »
- **Réponse retenue** : `id` sert dans la page (par exemple avec le `label`), `name` est envoyé au serveur et c'est lui que PHP lit.
- **Réponse rejetée ou modifiée** : la première explication était trop compliquée, j'en ai demandé une plus simple.
- **Vérification effectuée** : j'ai vu dans mon code que le `for` du `label` a la même valeur que l'`id` du champ. 
- **Apprentissage** :

### Échange n° 3

- **Partie / niveau** : partie 3, niveau 2
- **Essai seul avant le prompt** : 10 min. J'ai cherché dans la documentation, sans trouver.
- **Prompt envoyé** : « Montre-moi le 7 (pied de page) et comment mettre les dates côte à côte. »
- **Réponse retenue** : une `row` avec deux `col-md-6` pour les dates, et des classes pour centrer, griser et séparer le pied de page.
- **Réponse rejetée ou modifiée** : j'ai mis les classes du pied de page sur `<p>` au lieu de `<footer>`.
- **Vérification effectuée** : test avec F12. À 360 px, les dates sont l'une sous l'autre.
- **Apprentissage** : `col-md-6` prend toute la largeur sur téléphone et la moitié à partir de 768 px.

### Échange n° 4

- **Partie / niveau** : partie 4, niveau 2
- **Essai seul avant le prompt** : 5 min. Je pensais que `container-fluid` faisait replier le menu.
- **Prompt envoyé** : « Pour moi c'est la classe container-fluid qui permet au menu de se replier. »
- **Réponse retenue** : c'est `navbar-expand-lg`, qui replie le menu sous 992 px.
- **Réponse rejetée ou modifiée** : j'ai abandonné mon idée de départ, car `container-fluid` règle seulement la largeur.
- **Vérification effectuée** : test à 991 px puis à 992 px.
- **Apprentissage** : `lg` correspond à 992


---

## 4\. Erreurs et corrections

| Symptôme ou message | Cause trouvée | Correction | Comment l'éviter |
| :---- | :---- | :---- | :---- |
|  |  |  |  |

---

## 5\. Défi de niveau 3 (si réalisé)

- **Défi choisi** (A, B, C ou D) :  
- **Démarche suivie** :  
- **Résultat** (captures dans `journal/seance-01/captures/`) :  
- **Limites constatées** :

Pour le défi C (Tailwind), complétez la comparaison :

| Critère | Bootstrap | Tailwind |
| :---- | :---- | :---- |
| Nombre de classes sur la page liste |  |  |
| Lisibilité du HTML |  |  |
| Rapidité pour obtenir un premier résultat |  |  |
| Liberté de personnalisation |  |  |

---

## 6\. Auto-évaluation finale (sans IA, de mémoire)

**1\. Quatre balises sémantiques de structure et leur rôle**

**2\. Pourquoi associer `label` et champ avec `for` et `id` ?**

**3\. Effet de `col-md-6` à 500 px, puis à 900 px**

**4\. Différence entre `container` et `container-fluid`**

**5\. Priorité entre `style.css` et Bootstrap pour une même propriété**

**6\. Intérêt et coût d'un framework CSS**

---

## 7\. Bilan

- **Une notion maintenant claire** :  
- **Une notion encore floue** :  
- **Une ligne de code que je ne saurais pas expliquer** (fichier, ligne) :  
- **Part du travail assistée par l'IA** (estimation en %) :  
- **Question à poser en début de séance 2** :

### Niveau perçu après la séance

| Compétence | 1 | 2 | 3 | 4 |
| :---- | :---- | :---- | :---- | :---- |
| Structure d'une page HTML | ☐ | ☐ | ☐ | ☐ |
| Formulaire HTML | ☐ | ☐ | ☐ | ☐ |
| CSS (sélecteurs, boîte, priorité) | ☐ | ☐ | ☐ | ☐ |
| Grille Bootstrap | ☐ | ☐ | ☐ | ☐ |
| Tests responsive | ☐ | ☐ | ☐ | ☐ |

---

## 8\. Liste de contrôle avant rendu

- [ ] Pages validées sans erreur  
- [ ] Numéro ETU renseigné en tête de journal  
- [ ] Journal placé dans `journal/seance-01/` du dépôt public  
- [ ] Captures à 360, 768 et 1280 px dans `journal/seance-01/captures/`  
- [ ] Sources placées dans `seance-01/`, commits poussés  
- [ ] Tag `seance-01` créé et poussé