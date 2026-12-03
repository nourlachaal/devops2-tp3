# TP3 — Réponses

**Binôme :** NOM Prénom — NOM Prénom

> Répondez sous chaque question. Les mesures (durées, pourcentages) sont celles de **votre** machine.

## Partie 1 — Pyramide des tests

**Q1.** Pour chacun des dossiers `tests/unit`, `tests/component`, `tests/integration` et `tests/e2e`, indiquez : le niveau de la pyramide, l'outil utilisé, et si la stack Docker doit tourner pour l'exécuter.
**Réponse Q1.**

| Dossier | Niveau de la pyramide | Outil utilisé | Stack Docker nécessaire ? |
|---|---|---|---|
| `tests/unit` | Tests unitaires (base de la pyramide) | Vitest | Non : les fonctions de `lib/cours.ts` sont testées isolément, sans navigateur, sans réseau et sans Strapi |
| `tests/component` | Tests de composant | Vitest + Testing Library (navigateur simulé jsdom) | Non : le composant React est rendu seul, sans backend |
| `tests/integration` | Tests d'intégration | Vitest | Oui : les fonctions de `lib/api.ts` appellent le vrai Strapi (`http://strapi:1337`), qui doit donc tourner |
| `tests/e2e` | Tests de bout en bout (sommet de la pyramide) | Playwright (Chromium) | Oui : le navigateur teste le site déployé (`http://frontend:3000`), donc toute la stack (frontend, Strapi, PostgreSQL) |
**Q2.** Pourquoi la pyramide des tests est-elle large à la base et étroite au sommet ? Donnez au moins deux critères.
La pyramide est large à la base car les tests unitaires sont nombreux, et étroite au sommet car les tests E2E sont peu nombreux. Cela s'explique par plusieurs critères :

Vitesse : un test unitaire s'exécute en millisecondes, un test E2E pilote un vrai navigateur et prend plusieurs secondes.
Coût et maintenance : les tests de haut niveau demandent la stack complète et cassent plus facilement quand l'interface change.
Fiabilité : plus un test traverse de couches (réseau, base, navigateur), plus il risque d'être instable (flaky).
Localisation des erreurs : un test unitaire en échec désigne directement la fonction fautive, un test E2E en échec indique seulement qu'un problème existe quelque part.

On met donc beaucoup de tests rapides et précis en bas, et quelques tests lents qui valident les parcours utilisateur essentiels en haut.
## Partie 2 — Tests unitaires

**Q3.** Combien de tests sont exécutés et combien échouent ? Recopiez le message d'échec et expliquez ce que signifient `Expected` et `Received`.
**Réponse Q3.**

Lors de la première exécution, 17 tests ont été exécutés (9 dans `cours.test.ts`, 4 dans `CoursCard.test.tsx`, 4 dans `CoursFilters.test.tsx`) : 16 ont réussi et 1 a échoué.

Message d'échec :

    FAIL tests/unit/cours.test.ts > formatDuration > affiche une heure pleine sans minutes
    AssertionError: expected '1 h 0' to be '1 h'
    Expected: "1 h"
    Received: "1 h 0"

`Expected` est la valeur que le test attend (ici `"1 h"` pour `formatDuration(60)`) ; `Received` est la valeur réellement renvoyée par le code (`"1 h 0"`). L'écart entre les deux montre que `formatDuration` ajoute indûment « 0 » quand la durée est une heure pleine.
**Q4.** Quelle était la cause du bug dans `formatDuration` ? Expliquez pourquoi la correction fournie le résout.
**Réponse Q4.**

La dernière ligne de `formatDuration` renvoyait toujours `` `${hours} h ${rest}` `` : quand le reste de minutes vaut 0 (durée de 60 min), elle produisait « 1 h 0 » au lieu de « 1 h ». Le cas des heures pleines n'était pas géré.

La correction `return rest === 0 ? `${hours} h` : `${hours} h ${rest}`;` ajoute une condition : si `rest` vaut 0, on n'affiche que les heures, sinon on affiche heures et minutes comme avant.
**Q5.** Avant d'ajouter des tests : relevez la couverture (lignes, branches, fonctions) de `lib/cours.ts`. D'après le rapport HTML, quelles lignes ou branches ne sont pas couvertes ?

**Réponse Q5.**
Couverture de `lib/cours.ts` avant l'ajout des tests (bug corrigé) : instructions 88,23 %, branches 78,57 %, fonctions 85,71 %, lignes 93,33 %. La ligne 48 (`return normalize(c.title).includes(needle) || ...`) n'était pas exécutée : aucun test unitaire n'appelait `filterCours` avec une requête texte non vide, donc la branche `needle === ""` n'était jamais prise du côté « faux » et la recherche par titre/thème n'était jamais exercée.
**Q6.** Après l'ajout des deux tests fournis : quelle est la nouvelle couverture de `lib/cours.ts` ? Quelles lignes ou branches ces tests exécutent-ils qui ne l'étaient pas ? Reste-t-il quelque chose de non couvert, et pourquoi ?
**Réponse Q6.**
Après l'ajout des deux tests, la couverture de `lib/cours.ts` passe à : instructions 94,11 % (16/17), branches 100 % (14/14), fonctions 85,71 % (6/7), lignes 100 % (15/15).
Le test « combine la recherche et le niveau » exécute la ligne 48 et la branche où la requête n'est pas vide (recherche par texte combinée au filtre de niveau) ; le test « liste vide » exécute le cas d'un tableau vide. Ces chemins n'étaient pas exécutés avant.
Il reste une instruction et une fonction non couvertes : la fonction fléchée `(topic) => normalize(topic).includes(needle)` passée à `.some(...)` ligne 48. Aucun test ne l'appelle, car dans les cas testés le titre correspond déjà à la requête (l'opérateur `||` ne vérifie alors pas les thèmes). Les lignes sont pourtant à 100 %, parce que cette fonction est écrite sur la même ligne qu'une instruction déjà exécutée.
**Q7.** Quelle différence entre couverture de lignes et couverture de branches ? Un code couvert à 100 % est-il forcément sans bug ? Justifiez avec un exemple tiré de ce TP.
**Réponse Q7.**
La couverture de lignes mesure la proportion de lignes exécutées au moins une fois ; la couverture de branches mesure la proportion de chemins pris à chaque condition (`if`, ternaire, `||`, `&&`). Une ligne peut être exécutée sans que toutes ses branches le soient.
Un code couvert à 100 % n'est pas forcément sans bug : la couverture indique que le code a été exécuté, pas que son résultat a été vérifié. Exemple du TP : avant correction, `return `${hours} h ${rest}`` était exécutée (donc couverte) par le test « 1 h 30 », mais elle renvoyait « 1 h 0 » pour 60 minutes ; seul le test « heure pleine » a révélé le bug. De même, dans `cours.ts` toutes les lignes sont couvertes alors qu'une fonction (`.some(...)`) n'a jamais été appelée.
## Partie 3 — Tests de composant

**Q8.** Que vérifie `CoursCard.test.tsx` qu'un test unitaire de `formatDuration` ne vérifie pas ? Quel outil simule le navigateur, et dans quel fichier est-il configuré ?
**Réponse Q11.**
Ils vérifient le contrat entre le frontend et le vrai Strapi : l'URL et l'authentification utilisées, le format JSON réellement renvoyé, la transformation des données par `lib/api.ts`, la présence des 6 cours créés au démarrage. Aucun test unitaire ou de composant ne le fait, car ils n'utilisent pas de vrai backend.
**Q9.** Pourquoi les tests recherchent-ils les éléments par rôle ou par texte (`getByRole`, `getByText`) plutôt que par classe CSS ?
Rechercher par rôle ou par texte reproduit ce que perçoit l'utilisateur (et les technologies d'assistance) : un lien, un bouton, un texte visible. Les tests restent valables si on change le style ou la structure HTML, alors que les classes CSS sont un détail d'implémentation qui change souvent. Cela encourage aussi une interface accessible.
**Q10.** Pourquoi n'y a-t-il pas de test de composant pour `app/page.tsx` ? Quel niveau de test le couvre ?
`app/page.tsx` est un composant serveur Next.js qui récupère les cours auprès de Strapi (rendu côté serveur, préchargement partiel) : il dépend du réseau, du backend et du moteur Next.js, donc il ne se rend pas isolément dans jsdom. C'est le test de bout en bout (Playwright), qui exécute le site complet dans un vrai navigateur, qui le couvre.

## Partie 4 — Tests d'intégration

**Réponse Q11.**
Les tests d'intégration vérifient la communication réelle entre le frontend et Strapi : que `lib/api.ts` atteint bien `http://strapi:1337/api/courses`, que l'API renvoie les 6 cours du seed avec les champs attendus, triés par séance, que la fiche d'un cours est retrouvée par son `documentId` et que `null` est renvoyé pour un identifiant inexistant. Aucun test unitaire ni de composant ne le vérifie : ils n'utilisent aucun vrai backend, donc ils ne détecteraient ni un changement du format de l'API, ni une URL ou une authentification erronée, ni des données manquantes en base.

**Réponse Q12.**
Avec Strapi arrêté, les 4 tests d'intégration échouent (durée totale 16,75 s, chaque test attendant environ 3,8 s avant d'abandonner). Message obtenu :

    TypeError: fetch failed
    Caused by: Error: getaddrinfo ENOTFOUND strapi

Le nom d'hôte `strapi` n'est plus résolu par le DNS interne de Docker puisque le conteneur est arrêté, donc `fetch` dans `getCours` / `getCoursById` échoue.
Les tests unitaires et de composant passent toujours (19 tests sur 19) car ils testent des fonctions pures et des composants isolés : ils n'ont besoin ni du réseau ni de Strapi.
`--no-deps` empêche `docker compose run` de démarrer les services listés dans `depends_on` : sans lui, Strapi aurait été relancé avant les tests et ils auraient réussi, ce qui aurait masqué l'expérience.

**Réponse Q13.**
Non, un test d'intégration en échec ne signale pas forcément un bug dans le code. Preuve dans ce TP : l'échec ci-dessus vient seulement de l'arrêt de Strapi, alors que le code est correct. Autres causes possibles : données de test absentes ou modifiées (base vide, seed non exécuté), mauvaise configuration (URL, variable d'environnement, mot de passe), service pas encore prêt (timeout au démarrage), problème de réseau Docker, ou évolution du schéma de l'API côté backend.

## Partie 5 — Tests de bout en bout

**Réponse Q14.**
Le scénario qui échoue est « Parcours d'un visiteur › la fiche du cours d'introduction affiche sa durée » (`tests/e2e/parcours.spec.ts:27`). L'erreur est :

    Error: expect(locator).toBeVisible() failed
    Locator: getByRole('main').getByText('1 h', { exact: true })
    Expected: visible — Timeout: 5000ms — Error: element(s) not found

La capture d'écran montre la fiche « Introduction au DevOps » avec une durée affichée « 1 h 0 » au lieu de « 1 h » [vérifiez sur votre capture]. La trace permet de rejouer les étapes (ouverture de l'accueil, clic sur le cours, vérification de l'URL et du titre, qui passent) puis l'attente du texte « 1 h » qui n'apparaît jamais.
C'est le même bug que celui de Q3 : `formatDuration(60)` renvoie « 1 h 0 » au lieu de « 1 h ».
Le test échoue alors que le bug a été corrigé en partie 2 parce que le conteneur `frontend` exécute l'image construite en partie 0, avant la correction : modifier `cours.ts` ne change pas un conteneur déjà construit. Il faut reconstruire l'image avec `docker compose up -d --build frontend`. Après reconstruction, les 4 tests passent.

**Réponse Q15.**
Le test unitaire permet de trouver la cause le plus vite : il échoue en quelques millisecondes sur `formatDuration(60)` avec `Expected: "1 h"` / `Received: "1 h 0"`, ce qui désigne directement la fonction fautive dans `lib/cours.ts`. Le test E2E prouve que l'utilisateur est touché : le bug est visible dans le vrai site, affiché dans un navigateur, sur la fiche du cours. Mais il n'indique pas la ligne fautive, il faut remonter de l'écran jusqu'au code à l'aide du rapport et de la trace.

**Réponse Q16.**

| Niveau | Nombre de tests | Durée d'exécution | Besoin de la stack ? |
|---|---|---|---|
| Unitaire + composant | 19 | 5,57 s | Non |
| Intégration | 4 | 1,98 s | Oui (Strapi, et donc PostgreSQL) |
| E2E | 4 | 15,1 s | Oui (frontend, Strapi, PostgreSQL) |

Plus on monte dans la pyramide, moins il y a de tests et plus ils sont lents et dépendants de la stack.

**Réponse Q17.**
Un test « flaky » est un test qui réussit ou échoue de façon aléatoire sans que le code change (délai réseau, élément pas encore affiché, ordre d'exécution, données partagées), ce qui détruit la confiance dans la suite de tests.
Playwright réduit ce risque par plusieurs mécanismes : l'attente automatique avant chaque action (l'élément doit être présent, visible et actionnable) ; les assertions web comme `toBeVisible()` ou `toHaveCount(...)` qui réessaient jusqu'à un délai maximal (5000 ms dans notre échec : « waiting for ... ») au lieu de lire l'état une seule fois ; l'exécution avec un seul worker (`Running 4 tests using 1 worker`) qui évite les interférences entre tests ; et les locators par rôle ou par texte, stables quand le style change.
## Partie 6 — SonarQube

**Q18.** Collez votre `sonar-project.properties` complété et expliquez chaque valeur ajoutée. Pourquoi exclut-on `app/**` et `lib/api.ts` du calcul de couverture ?

**Q19.** Analyse avec le Quality Gate TP3 : statut du gate et conditions en échec ; nombre de bugs, vulnérabilités, security hotspots et code smells ; couverture ; taux de duplication.

**Q20.** Expliquez la différence entre bug, vulnérabilité, security hotspot et code smell, avec un exemple tiré de votre rapport quand il en existe.

**Q21.** Ouvrez la vulnérabilité : quelle règle est en cause et quel est le risque ? Expliquez la correction fournie : d'où vient maintenant le mot de passe, et par quel chemin arrive-t-il jusqu'au code ? Pourquoi un secret dans le code est-il dangereux, même dans un dépôt privé ?

**Q22.** Quels code smells la correction fournie de `CoursList.tsx` fait-elle disparaître ? Pour chacun : règle, sévérité, explication, et ce qui, dans le nouveau code, règle le problème.

**Q23.** Où se trouve le code dupliqué ? Comment le supprimer ? (Ne le faites pas, décrivez seulement.)

**Q24.** Qu'est-ce que la dette technique dans SonarQube et comment est-elle exprimée ? Valeur avant et après vos corrections.

**Q25.** Que signifie « New Code » dans SonarQube ? Quelles conditions du gate TP3 portent sur le nouveau code ? Pourquoi SonarQube recommande-t-il de juger le nouveau code plutôt que le code global ?

**Q26.** Avec `sonar.qualitygate.wait=true`, que fait le scanner quand le Quality Gate est rouge ? Pourquoi est-ce utile dans un pipeline CI ?

## Partie 7 — Synthèse

**Q27.** Proposez l'ordre des étapes d'un pipeline CI pour ce projet (build, tests unitaires, intégration, E2E, analyse Sonar…) et justifiez-le. Quelles étapes doivent bloquer le merge d'une pull request ?
