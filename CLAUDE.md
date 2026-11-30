# todolist-app

**MyTodo** — app web personnelle (todo + deadlines + CRM fournisseurs/produits). **Mono-utilisateur** (Google Auth, doc Firestore `users/{uid}`). **Production**, page statique servie depuis `main` (GitHub Pages / équivalent).

## Stack & structure

- **Tout dans `index.html`** (monolithique, pas de build, pas de lint), en **vanilla JS** : un gros `<script>` (CRM, Corbeille, persistance, `render()`), suivi d'un second `<script>` qui contient le module **`TD`** (onglets Aujourd'hui et Projet, voir point 1). **Plus de React ni de Babel** (retirés le 30 nov. 2026 avec les anciens écrans Projet et Planning). Tests : scripts Node de `../outils-verif/` (Chrome headless par `cdp.mjs`).
- **Firebase v8 compat** chargé via CDN (`firebase.auth()`, `db.collection(...)`). **Ne pas migrer vers v9 modulaire.**
- **Cache local** : `localStorage["todolist-data-v3"]` (constante `SK`). Changer le suffixe casse tous les caches.
- Fichiers : `index.html`, `README.md`, `LICENSE`, `.gitignore`, plus les **4 fichiers de l'app installable** (`manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` — août 2026). Rien d'autre. ⚠️ Ces 4-là **ne peuvent pas** être inlinés dans `index.html` : un service worker doit être un fichier servi depuis l'origine (portée), et Chrome exige manifeste + service worker + icône ≥ 192 px pour proposer l'installation. C'est la seule exception au mono-fichier.
- **App installable (PWA)** : `display:"standalone"` → une fois ajoutée à l'écran d'accueil, l'app s'ouvre **sans le bandeau du navigateur** (c'était la demande de Romain, août 2026 : « on a l'impression d'être encore sur navigateur »). `theme_color:#ffffff` = la barre d'état Android prend la couleur de l'en-tête blanc de l'app. `sw.js` est **réseau d'abord pour la navigation** : `index.html` n'est jamais servi depuis le cache tant que le réseau répond, sinon un push sur `main` ne serait plus visible ; le cache ne sert qu'au hors-ligne, et les requêtes tierces (Firebase, Google Fonts, CDN React/Babel) ne sont pas interceptées. Le service worker n'est enregistré **qu'en HTTPS** (pas en `py -m http.server`) pour ne jamais brouiller le développement local. L'entrée « Installer l'application » du menu du rond d'initiales n'apparaît que si Chrome émet `beforeinstallprompt` (`pwaInstall`/`pwaPrompt`) — elle disparaît d'elle-même une fois l'app installée, et n'existe pas sur iOS (installation manuelle via Partager → Sur l'écran d'accueil).

## Carte de l'app — menu & fonctionnalités

**Sidebar** (tableau `tabs`, dispatch `S.tab` → renderer). `sT(k)` change d'onglet. **Onglet par défaut : Aujourd'hui.** Onglets : **Aujourd'hui** (`today`), **Projet** (`tasks`), Fournisseurs (`crm`). *(Planning et l'ancien écran Projet supprimés le 30 nov. 2026 — voir point 1 ; onglet Projets (CRM projets) supprimé le 30 nov. 2026 — voir point 4 ; Temps masqué en août 2026 — voir point 2 ; Prix masqué en août 2026 — voir point 5.)* **Largeur** : 1 024 px et plus = barre de 248 px façon Habit (`.sb-head` : logo, « MyTodo », date du jour ; onglets en ligne icône + libellé ; **projets `.ncats` sous l'onglet Projet**, rendus par `TD.navCats()`, réordonnables au glisser) ; de 601 à 1 023 px = rail de 74 px (projets masqués, choisis par l'entête de l'onglet Projet) ; 600 px et moins = barre d'onglets en haut. **La Corbeille n'est PAS dans le rail** : elle vit dans le **menu du rond d'initiales** en bas de sidebar (`avMenu` transient, ouvert au **clic**, `avToggle`/`avClose`/`avGo`, fermé par le listener `document click` global ; contient nom + état de sync + Corbeille + Déconnexion).

1. **Aujourd'hui** (`tab:"today"`) et **Projet** (`tab:"tasks"`) — module **`TD`** (IIFE dans le second `<script>`, rendu dans `#td-root`). **Demande de Romain du 30 nov. 2026 : « quasi une copie de Habit »** — le code est repris de `C:\Users\romain.saintilan\Projets\Habit\public\app.js` (lecture seule) : mêmes lignes de tâche, mêmes menus, même ajout, même glisser-déposer. Avant de modifier un comportement, lire la fonction de même nom dans Habit et son `CLAUDE.md`. L'ancien écran Projet (composant React `Flux`) et l'onglet **Planning** ont été **supprimés** (dernier commit qui les contient : `81f2f86`).
   - **Modèle `S.td`** (persisté, voir « Persistance à 6 endroits ») : `{cats:{id→{title,num,order}}, lists:{id→{title,catId,order}}, tasks:{id→tâche}, people:[noms], mig:1}`. Une **liste** (`lists`) est rangée dans un **projet** (`cats`) ; toute liste a un projet (`TD.ensure`). Liste par défaut d'identifiant fixe `inbox` (« Sans projet », créée par `ensureInbox`). Tâche : `listId`, `parentId` (un seul niveau de sous-tâche), `title`, `note`, `done`, `doneAt`, `order`, `tord` (rang dans Aujourd'hui), `due` + `time` (`HH:MM`, roulettes), `deadline` (date limite, sans effet sur Aujourd'hui), et trois champs **propres à MyTodo** (choix de Romain du 30 nov. 2026) : `wait` (date de relance `AAAA-MM-JJ`, ou `9999-12-31` = sans date), `prog` (en cours), `who` (nom de la personne) ; le projet porte `num` (n° d'affaire, ex. OPP25-000063-FR). Écritures par `put(type,obj)` / `del(type,id)` → `dirty()` → `save()` de l'application une fois par tour d'événements (rien en mode `?demo`). ⚠️ `D` est un Proxy vers le `S.td` courant : `S.td` est remplacé à chaque chargement cloud, ne jamais en garder une référence.
   - ⚠️ **Vocabulaire à l'écran inversé par rapport au code (demande de Romain du 30 nov. 2026, soir ; validé par lui en production sur ordinateur et téléphone le même jour)** : une **catégorie** (`S.td.cats`, fonctions `cat*`) s'affiche **« Projet »** et porte le **numéro** (`cats[id].num`, saisi dans la feuille du projet, affiché devant le nom par `catLabel`) ; une **liste** (`S.td.lists`, fonctions `list*`) s'affiche **« Liste »**. Les identifiants du code n'ont pas été renommés. Le mot « catégorie » ne doit plus apparaître à l'écran. `lists[id].num` n'est plus saisi ni affiché : `TD.ensure` le replie dans le nom de la liste (`num + ' ' + title`). Dans Aujourd'hui et en haut de la page d'une tâche sur téléphone (`.tp-list`), la tâche porte « projet · liste » (`.pj` = projet). Un nom de projet s'affiche tel que saisi, majuscules comprises (`catName`, demande de Romain du 30 nov. 2026 : avant, un nom tout en majuscules passait en minuscules). La feuille d'une liste n'a plus de titre : nom, sélecteur « Projet », « Supprimer la liste ». Les puces ci-dessous emploient le vocabulaire de l'écran : projet = `cats`, liste = `lists`. Test : `../outils-verif/check-td-proj.mjs` (24 contrôles, ordinateur et téléphone).
   - **Aujourd'hui** (`viewToday`, `todayItems`) : tâches non terminées dont `due` ≤ aujourd'hui (étoile) **ou dont la relance est arrivée** (`wait` ≤ aujourd'hui, mention « à relancer ») — `inToday`. Elles **quittent l'onglet Projet**. Ordre = `tord` (glisser), arrivée = `tord:-Date.now()` (en tête). Tâche principale + ses sous-tâches = bloc `.tblk`. Panneau « En attente » (`aside.tside`) : tâches du jour mises en attente (`isWait` : `wait` > aujourd'hui). Champ « Ajouter une tâche » → tâche datée du jour dans `inbox`. La ligne porte « projet · liste » (`.pj` = projet), sauf pour la liste `inbox`. Compteur « N sur M ».
   - **Projet** (`viewTasks`, `listCards`) : entête = projet « n° `.lnum` + Nom ▾ » (`catHead`, menu `openCatMenu` avec « Nouveau projet », ⋮ = feuille du projet `sheetCat` : nom, numéro) ; une section `.lcol` par liste (nom, terminées/total, ⋮ = feuille de la liste `sheetList` : nom, sélecteur « Projet », supprimer), en colonnes CSS de 300 px (`.lgrid`) ; champ « Ajouter une tâche » en tête de chaque liste ; volet « Terminées (n) » replié ; bouton « Nouvelle liste » ; projet sans liste = « Aucune liste dans ce projet. ».
   - **Ligne de tâche** (`taskRow`, la même partout) : rond (pointillé + pause si en attente, bleu à moitié plein si en cours), titre, ligne d'infos `.meta`, étoile (`task-today`), menu ⋮ (`openTaskMenu` : en attente jusqu'à demain / jusqu'au… / sans date / reprendre, en cours, ajouter une date, sous-tâche, supprimer, « Déplacer vers » toutes les listes, celles du projet de la tâche d'abord). **Suppression sans corbeille ni confirmation**, comme Habit (la Corbeille ne reçoit que l'ancien modèle).
   - **Édition** : ordinateur (plus de 600 px, `wide()`) = **sur place** dans la ligne (`taskInline` : titre, détails, pastilles date / heure / date limite / attente / en cours / personne ; clic dehors, Entrée ou Échap referme) ; téléphone = **page de la tâche** plein écran (`taskPage`, avec tâches secondaires et « Marquer comme terminée » ; la touche retour la ferme : `pushEdit`/`endEdit`/`hist`/`skipPop`). Saisie enregistrée 400 ms après la frappe (`editFn`/`flushEdit`), jamais de rendu depuis `input`.
   - **Glisser-déposer** (pointer events, aucun rendu pendant le geste) : tâches de l'onglet Projet = `dragDown`→`dragEnd`/`commitOrder` (état `DR` ; d'une liste à l'autre ; 36 px vers la droite = sous-tâche ; balayage latéral au doigt = retrait) ; Aujourd'hui, listes (par leur entête) et projets = `sortDown`→`sortEnd` (état `SR`, conteneur `.sbox[data-kind=today|lists|cats]`, lignes `.srow`). Doigt = appui long 250 ms ; souris = 5 px.
   - **Téléphone** (600 px et moins) : champs « Ajouter » masqués (`.byfab`), bouton **+** flottant `#td-fab` (`fabAdd`, menu « Ajouter dans » si le projet a plusieurs listes, second toucher = annuler). Les règles sont dans le bloc `@media(max-width:600px)` de fin de `<style>`.
   - **Intégration** : `render()` de l'application crée `#td-root` puis appelle `TD.mount()` (sinon `TD.leave()`) ; il ne rend rien pendant un glisser (`TD.dragging()`). `_takeCloud` passe par `TD.syncRender()` (rendu différé pendant un glisser ou une saisie). `migrateData()` appelle `TD.ensure()` (dans un `try` : une erreur n'empêche pas l'application de s'afficher). Les écouteurs globaux du module ne traitent que le DOM marqué `.td`, `.td-menu`, `.ncats`, `#td-fab` (`inTd`) — d'où le CSS entièrement préfixé `.td`. Feuilles du bas dans `#td-sheet`, menus `.td-menu` (ajoutés au `body`). ⚠️ `TD` est un `const` de script : `window.TD` n'existe pas, tester par `typeof TD!=='undefined'`.
   - **Migration `migrateFlux`** (une fois, drapeau `S.td.mig`) : chaque projet de l'ancien écran (`S.flux`) → liste `p-<id>` du projet `general` (« Général ») ; tâches **non terminées** → tâches de même identifiant ; checklist → sous-tâches `<tâche>-<item>` ; goutte du jour → `due` = jour de la migration ; statut `wait` → `wait` = relance ; `doing` → `prog` ; personne → `who` ; `todayOrder` → `tord`. **`S.flux` reste persisté tel quel, plus jamais affiché ni modifié** (étapes et dates limites de projet du Planning comprises) : ne pas le retirer des zones de persistance. Copie de secours de `S.td` dans `localStorage["mytodo-td-bak"]` : si un onglet resté sur l'ancienne version réécrit le document Firestore sans `td`, `TD.ensure` reprend cette copie au lieu de remigrer.
   - **Tests** : `../outils-verif/check-td.mjs` (47 contrôles, ordinateur 1 440 px et téléphone 390 px, mode `?demo`, environ 7 min), `check-td-mig.mjs` (13 contrôles de migration), `check-td-sync.mjs` (6 contrôles de persistance), `check-sync.mjs` (14), `check-td-proj.mjs` (24) — tous passés le 2026-11-30. ⚠️ `cdp.mjs` lance Chrome avec `--disable-background-timer-throttling`, `--disable-backgrounding-occluded-windows` et `--disable-renderer-backgrounding` : sans elles, Chrome headless retarde les `setTimeout` de la page (enregistrement à 400 ms, focus à 30 ms) et les contrôles d'édition sur place échouent au hasard. Lancement : `PROF=<dossier de profil Chrome vide, chemin long> node check-td.mjs` (avec `C:\Users\ROMAIN~1.SAI\…` Chrome ne démarre pas). **Non vérifié** : glisser au doigt (`Input.dispatchTouchEvent` sans réponse dans ce Chrome headless), connexion Google, migration sur les données réelles. Les scripts qui visaient l'ancien écran Projet ont été supprimés de `../outils-verif/` le 30 nov. 2026 : il ne reste que `cdp.mjs` et ces cinq tests.
2. **Temps** (`tab:"time"` → `rTS`) — **DÉSACTIVÉ (masqué) depuis août 2026** : retiré du tableau `tabs` de la sidebar et `S.tab==="time"` redirigé vers `"today"` dans `render()`. **Tout le code est conservé** (`rTS`, helpers `ts*`, CSS, `S.timesheet` toujours persisté aux 6 zones) pour réactivation facile — remettre l'entrée dans `tabs` et retirer `"time"` de la redirection (commentaire en place dans `render()`). Description historique : **feuille de temps hebdo indépendante**, modèle propre `S.timesheet={projects:[{id,name,tasks[]}], weeks:{[lundiISO]:[{projId,rows:[{taskId,h:[7]}]}]}}`. Projets (repliables) → tâches → heures/jour ; somme par projet ; navigation semaine (`S.wo`) ; reprise (prefill) des projets de la semaine précédente, matérialisée à la 1re édition ; ajout/retrait/renommage projets & tâches (`ts*` helpers). Saisie des heures via `oninput`+recalc DOM ciblé (pas de re-render → focus/tab préservés). **Aucun lien** avec l'écran Projet ni le modèle legacy.
3. **Fournisseurs** (`tab:"crm"` → `rCRM` ; ⚠️ clé d'onglet et état `S.crm*` gardent le nom historique `crm`) — 2 vues `S.crmView` : **Fournisseurs** / **Produits**. Fournisseur = `{name, products[], contacts[]}` ; `S.crm.preferred`. Sync Google Contacts (People API, scope `contacts.readonly`, bouton « Resync », matching via `crmMatchOrg`/`contactAlias`). **Recherche étendue aux contacts** (août 2026) : en vue Fournisseurs, la recherche matche aussi nom/email/téléphone des contacts (`ctHit`), et la carte du fournisseur s'ouvre alors automatiquement. **Contacts : réattribution et suppression uniquement** (helpers `crmCt*`, transient `crmCtMv`) — **pas d'édition ni d'ajout manuel des champs nom/email/tél** (décision Romain : pas de sync retour vers Google Contacts, donc les fiches restent la source de vérité). Par contact : icône flèches ⇄ = combobox « Attribuer à… » (`.ctmv`, filtre + clic `onmousedown` → `crmCtMvTo` déplace le contact vers l'autre fournisseur), croix = suppression. Un contact déplacé passe `src:'m'` en gardant son `gId` : `gcRemap` construit un Set des `gId` présents en manuel (tous fournisseurs) et saute ces entrées People, sinon la resync annulerait le déplacement ou dupliquerait. Un contact Google supprimé est mémorisé dans `S.crm.contactHide[gId]` pour ne pas revenir à la resync. Autocomplete produits via les helpers partagés `acOpen`/`acFilter` (`ac*`, hérités de l'ancien onglet Tâches — toujours vivants, ne pas casser).
4. **Projets** (CRM projets / technos) — **SUPPRIMÉ le 30 nov. 2026** (demande de Romain : onglet plus utilisé). `rPC`, `rPCCard`, tous les helpers `pc*` sauf `pcNorm`, `PC_TYPES`/`PC_SOLUTIONS`/`PC_LINKS`/`PC_ICO`, l'icône `SB_ICONS.projects`, les états `S.pjView`/`S.pjQ` et le CSS propre (`.prow`, `.pc-back`/`.pc-card`, `.fld`, `.frow`, `.trow`, `.splink`, `.xlnk`) ont été **retirés du code** (dernier commit qui les contient : `6dbfc43`). **`S.projCrm={technos, projects}` reste persisté** aux 6 zones et **`pcNorm` reste appelé aux 3 points de chargement** : les projets saisis ne sont pas perdus, le blob est dormant. Un `S.tab` enregistré à `"projets"` est redirigé vers `"today"`. Ne pas retirer `S.projCrm` des zones de persistance sans demande explicite.
5. **Prix** (`tab:"price"` → `rPL`) — **DÉSACTIVÉ (masqué) depuis août 2026** : la base de prix a migré vers le coffre Obsidian (`Devis/`, skill `devis`). Retiré du tableau `tabs` de la sidebar et `S.tab==="price"` redirigé vers `"today"` dans `render()`. **Tout le code est conservé** (`rPL`, helpers `pl*`, CSS `.pl-*`, `S.priceLib` toujours persisté aux 6 zones — les devis saisis restent dans Firestore/localStorage) pour réactivation ou export ultérieur — remettre l'entrée dans `tabs` et retirer `"price"` de la redirection (commentaire en place au-dessus de `tabs`). ⚠️ Le combobox `.pl-combo-*` reste le pattern de référence pour tout champ « liste + recherche » (cf. Conventions) — ne pas supprimer ce CSS. Description historique : Bibliothèque de prix (vue large `main-wide`). Devis `S.priceLib.quotes[]` à N lignes d'équipement (`lines[]`), schémas de champs dynamiques par sous-catégorie `S.priceLib.schemas{}` (form-builder), table filtrable/triable, édition inline, fusion de devis (`plMerge*`), import depuis bloc structuré collé (JSON produit par Claude). Voir « Pièges spécifiques ».
6. **Corbeille** (`tab:"trash"` → `rTR`) — éléments supprimés (`S.trash[]`), restaurer / vider. **Accessible uniquement par le menu du rond d'initiales** (voir Sidebar) ; c'est aussi le renderer de repli du routing (`else h+=rTR()`).

> **Onglet « Notes » supprimé** (juillet 2026). `rFB`, tous les helpers `fb*`, le CSS `.n2wrap`, l'icône `SB_ICONS.feedback` et l'état transient `S.fbQ` ont été **retirés du code**. En revanche **`S.feedback` reste persisté** (chargement cloud, cache localStorage, migration, fallback, `dataSnapshot`) : les notes existantes ne sont pas perdues, le blob est simplement dormant. Un `S.tab` sauvegardé à `"feedback"` est redirigé vers `"today"`. Ne pas retirer `S.feedback` des zones de persistance sans demande explicite.

> **Ancien onglet « Tâches » supprimé.** Les renderers `rGT`/`rDN`/`rTM` (+ sous-onglets Planning/Projets/Terminé/Temps auto-calculé) ont été retirés du code ; l'écran Projet le remplace. Quelques helpers de l'époque survivent (morts mais **entrelacés** avec l'autocomplete `ac*` encore utilisé par le CRM, et des `let` top-level `_acSel`/`addCard` lus par `acFilter`) — ne pas supprimer à l'aveugle. Le modèle legacy `S.projects` (Action/Projet) n'est plus rendu nulle part ; il ne subsiste que via `S.trash`/`S.archive` (Corbeille).

**Modèle de données** (état global `S` ; persisté : `projects, trash, archive, globalOrder, crm, projCrm, feedback, priceLib, flux, td, timesheet`) :
- **`S.td`** : tâches, listes et projets des onglets Aujourd'hui et Projet (point 1). **`S.flux`** : données de l'ancien écran Projet, dormantes (source de la migration, ne pas retirer). **`S.timesheet`** : voir onglet Temps.
- **Action** (legacy, plus rendu) : `{id, title, text, urgency, status:"todo"|"done", deadline, scheduledDate, waitReason, timeH, doneDate, taskId, paused, priority}`.
- **Projet** (legacy) : `{id, number, name, deadline, actions[], tasks:[{id,title}]}`. Inbox réservée `__inbox`. Ne survit que pour `S.trash`/`S.archive`.
- `globalOrder[]`, `openProjects`/`openTasks`/`ex` = états legacy de l'ancien onglet Tâches (plus utilisés à l'écran).

## Commandes utiles

```bash
py -m http.server 8000                    # puis http://localhost:8000
grep -nE "^function r[A-Z]" index.html    # liste les renderers (rXX)
grep -n "^// ▼ " index.html               # liste les ancres (à poser au fil des ajouts)
```

**Workflow git** : travail Claude sur `claude/<slug>` ; **merge squash dans `main` sans demande explicite** (décision Romain, août 2026) — fusionner et pousser dès que le travail est terminé et vérifié. Messages courts à l'impératif, en anglais, préfixe type `feat:` / `fix:` / `docs:`.

## Conventions

> **Direction visuelle : thème _clair Ekopak_ (migration terminée juillet 2026).** L'app suit intégralement le design system Ekopak — fonds clairs (`--surface-card` blanc, `--surface-page`/`--surface-sunken`), bleu profond `#0f3f93` (`--ekopak-deep-blue`), dark blue `#1a2853` (rail + `--text-strong`), accents light-blue `#81d0f5`/corail/lime, ombres bleutées douces, police **Montserrat**. Jetons **inline sous `:root`** en tête du `<style>` — ⚠️ le dossier `../ekopak-design/` **n'est PAS déployé** (prod = `index.html` seul) : aucun `<link>` ni asset externe, tout auto-contenu (logos/icônes en **SVG inline**). *(L'ancien aperçu `revision.html` a été supprimé — ne plus s'y référer.)* **Tous les écrans sont migrés** : rail, Aujourd'hui, Projet (statuts, sous-tâches, Planning, Notes projet), Prix, Temps, CRM, Corbeille, Notes, écran de connexion. **Plus aucun écran néon sombre.** Suivre le guide visuel des Conventions ci-dessous pour toute nouvelle UI.

- **Identifiants ultra-courts** (le code est dense par choix) : état global `S`, helpers `gid()`, `esc()`, `save()`, `render()`. Renderers par onglet : `rGT` (tâches du jour), `rDN` (deadlines), `rTM` (templates), `rCRM`, `rTR` (corbeille).
- **Pose une ancre `// ▼ <nom>`** au-dessus de toute fonction-clé que tu ajoutes — la nav du fichier en dépend.
- **Pattern de rendu** : `render()` reconstruit tout `app.innerHTML`. Pas de diff, pas de framework.
- **Saisie** :
  - `oninput` (sans re-render) quand l'identité du champ est un **id stable** (texte, étapes…). Préserve le focus.
  - `onchange` (avec re-render) quand l'identité **est** la valeur (renames de produits, etc.).
  - **Jamais `render()` depuis un `oninput`** sur input texte → perte focus garantie. OK depuis `onchange` toggle/select et click button.
- **`esc()` obligatoire** sur toute valeur dynamique injectée en HTML (XSS).
- **Icônes** : SVG inline dans `SB_ICONS`. Onglets déclarés dans le tableau passé à la sidebar.
- **Pop-up : éviter `alert/confirm/prompt` natifs** (style hors-thème) → utiliser une **modale claire** (overlay + carte `.cf`, cf. CRM/Corbeille) ou le `toast()` global. `confirm()`/`alert()` natifs restants à migrer quand on retouche la zone : suppression/fusion de devis et validation de nom de champ (Prix), déconnexion (`doLogout`), fallback copie.
- **Recherche dans une liste : interdiction de `<datalist>`** — la « bulle blanche » native du navigateur est hors thème et a été explicitement rejetée. Pour tout champ « liste + recherche libre » (filtre, autocomplétion, picker), utiliser le combobox custom `.pl-combo-*` (cf. Bibliothèque de prix) : input + dropdown `position:absolute` thème dark, items cliquables via `onmousedown` + `preventDefault` (sinon le blur ferme avant le click). État global transient `{key, query}` partagé entre tous les comboboxes (un seul ouvert à la fois).
- **Pas d'emoji décoratif** dans les nouvelles UI — privilégier SVG inline. Le `🌊` de connexion a été retiré ; emojis legacy restants à remplacer au fil des retouches (indicateurs sync `✓ ✗`, quelques titres de section).
- **Inputs number sans spinner** — règle CSS globale recommandée : `input[type="number"]{-moz-appearance:textfield;appearance:textfield}` + suppression `::-webkit-inner/outer-spin-button`. Aucune flèche up/down nulle part.
- **Charte CSS variables `:root`** (à mettre en place quand on retouche le style) : espacements (`--space-xs/sm/md/lg/xl`), hauteurs boutons (`--btn-h-sm/md/lg`), rayons (`--radius-sm/md/lg`). Si une valeur revient ≥ 3 fois → variable plutôt qu'inline.
- **Style visuel : thème clair Ekopak** (le néon sombre est abandonné — ne PAS créer de nouveaux glow/fonds sombres). Toute nouvelle UI suit les jetons `:root` (`--ekopak-deep-blue`, `--surface-card`, `--text-strong`, `--border-subtle`, `--deep-blue-50/100/200`, `--light-blue-100/600`, `--coral-50/600`, `--lime-600`, `--neutral-*`, `--shadow-xs/sm/lg/brand`, `--pl-ring`) et Montserrat.
  - **Structure d'écran type** : conteneur `main main-wide` → `<div class="X2wrap">` (`height:100vh;overflow:hidden;flex column;Montserrat`) → en-tête `.htop` (overline `.ov` light-blue majuscule + `<h1>` `--text-strong` ; actions à droite après un `.grow`) + zone scrollable `.list`/feuille. Références : Temps `.t2*`, CRM `.c2*`, Corbeille `.k2*`, Prix `.pl-*`.
  - **Cartes** : `--surface-card` + `1px solid var(--border-subtle)` + `radius 12-14px` + `var(--shadow-xs)`. Jamais de fond sombre ni de glow.
  - **Boutons** : primaire = fond `--ekopak-deep-blue` + texte blanc + `--shadow-brand` ; sobre = fond blanc + `1.5px solid var(--deep-blue-200)` + texte deep-blue, hover `--deep-blue-50` ; destructeur = corail (`--ekopak-coral`/`--coral-600`, hover fond `--coral-50`).
  - **Segment/toggle** : `.seg` = fond `--surface-sunken`, bouton actif = fond blanc + texte deep-blue + `--shadow-xs`.
  - **Badges/pills** : `radius 999px`, deep-blue sur `--deep-blue-50` (défaut) ou light-blue sur `--light-blue-100` (info/contacts).
  - **Champs** : bordure `--border-default`, focus `border-color:var(--ekopak-light-blue)` + `box-shadow:var(--pl-ring)`.
  - **Chevrons** : SVG pivotant 90° via classe `.op`/`.open` (`transition:transform .15s`).
  - **Modales** : overlay `rgba(26,40,83,.28)` + carte blanche `--shadow-lg` (classe `.cf`) ; boutons Annuler (texte muted) / action (deep-blue, ou corail si destructeur). Remplacent `confirm()` natif. Les onglets Aujourd'hui et Projet utilisent à la place les **feuilles du bas** de Habit (`#td-sheet`, `openSheet`/`confirmSheet`).
  - **Toast** : helper global `toast(msg)` — `.ek-toast` navy ajouté au `body` (survit au `render()`), auto-dismiss ~2,6 s.
  - **Accents sémantiques** : **lime** (`--lime-600`) = fait/validé (cases cochées) ; **corail** = destructeur/urgent ; **light-blue** = accent/info. Utiliser avec parcimonie.
  - **Scoping** : styles d'un écran scopés sous son conteneur (`.t2wrap`/`.c2wrap`/…) pour éviter les collisions de classes génériques (`card`, `item`, `badge`, `chev`, `cf`…).
  - **Mobile (août 2026)** : toute l'adaptation téléphone vit dans **UN bloc `@media(max-width:600px)` en fin de `<style>`** (après `.c2wrap` et le CSS `.td`, sinon la cascade ne passe pas) — le rendu ordinateur est inchangé. **Barre d'onglets en HAUT** (`.sidebar{top:0}`, 63 px = 6 + 50 + 6 + 1 px de bordure, plus `env(safe-area-inset-top)`), hauteur exposée par la variable **`--tabbar-h`** définie sur `:root` dans le bloc `@media` — les écrans CRM et Corbeille valent `calc(100dvh - var(--tabbar-h))` et `.main` porte le `margin-top` correspondant ; changer la hauteur de la barre = changer cette seule variable. Le menu du rond d'initiales s'ouvre vers le **bas** (`.avatar-menu{top:calc(100% + 6px)}`). `.main{padding:0}` : chaque écran gère son rembourrage (`#td-root{padding:0 14px 120px}` pour les onglets Aujourd'hui et Projet, qui défilent avec la fenêtre). La balise viewport porte **`interactive-widget=resizes-content`** : sans elle, Chrome Android ne réduit que la fenêtre visuelle à l'ouverture du clavier et sort la barre d'onglets de l'écran (iOS ignore cette directive). L'app installée est verrouillée en **portrait** (`"orientation":"portrait"` dans `manifest.json`). Cibles tactiles élargies par `::after{position:absolute;inset:-10px}`. Champs de saisie forcés à 16 px (sinon iOS zoome au focus). *(Les règles de l'ancien écran Projet — en-tête sur une ligne, feuille de détail, Planning en cartes — ont été retirées avec lui le 30 nov. 2026.)*

## Pièges spécifiques

- **Modèle `S.priceLib.quotes[]`** : un devis porte `lines:[{id,product,values}]` (N équipements sous 1 réf/dossier) + `projet` (texte). Les champs legacy `product`/`values` au niveau devis sont un **miroir de la 1re ligne** (compat tableau, pas encore retirés). Migration additive idempotente via `plMigrateLines` (appelée par `plEnsure`). Champs texte de saisie : `oninput` ne re-render JAMAIS (suggestions via combobox `.pl-combo-static` + CSS `:focus-within`).
- **Persistance à 6 endroits** : tout nouveau champ ajouté à `S` doit être propagé dans **toutes** ces zones, sinon perte au reload ou à la sync :
  1. `loadFromCloud` (lecture Firestore)
  2. Écriture cache localStorage juste après le load cloud
  3. Bloc de migration premier login
  4. Fallback `catch` localStorage
  5. `saveToCloudNow` (objet `data`)
  6. `save()` (écriture localStorage)
- **Limite Firestore 1 MB par doc** — `users/{uid}` contient TOUT le state. **Ne JAMAIS stocker d'images en data URL inline** (screenshots de notes/feedback, avatars). `stripImgs()` est appelé avant `set()` mais ne couvre pas tout. Symptôme : `saveToCloudNow` échoue silencieusement → cloud gelé, divergence local/prod.
- **Synchro multi-appareils (sept. 2026, correctif « coches du téléphone perdues »)** : avant, un onglet ordinateur resté ouvert réécrivait **tout** le document Firestore avec son état ancien au premier clic, même visuel (l'ancien écran Projet appelait `save()` à chaque `setState`), et effaçait les coches faites entre-temps sur le téléphone. Désormais : `S._cloudTs` = `_ts` de la version cloud connue ; `_saveToCloudNow` **n'écrit rien si le contenu est identique** à `_cloudJ` (JSON à clés triées — Firestore ne rend pas les clés dans l'ordre), sinon relit le `_ts` cloud et, **s'il a bougé, n'écrase pas** : recharge le cloud (`_takeCloud` → `TD.syncRender()` ou `render()`) et prévient par `toast()` — la dernière modif locale est alors perdue, assumé. `refreshFromCloud` au retour sur l'onglet (`visibilitychange`), au `focus` et à `online`. Le cache localStorage porte `_base` (version cloud dont il dérive) : au chargement, « plus récent gagne » ne repousse le cache que si `_base` = `_ts` cloud. Lectures/écritures sérialisées par `_syncRun`. Tout appel direct à `saveToCloudNow()` doit d'abord poser `S._dataTs=Date.now()`, sinon rien n'est écrit. Test : `outils-verif/check-sync.mjs` (deux appareils simulés, faux Firestore).
- **Debounce save 1500 ms sans flush beforeunload** — fenêtre de perte si reload/fermeture < 1.5 s après une modif. À durcir si problème : ajouter un `flushSaveBeforeUnload` (clear `saveTimer` + `saveToCloudNow()` synchrone sur `beforeunload`/`pagehide`).
- **Renames** : un rename de produit doit aussi mettre à jour `S.crm.suppliers[].products`, `S.crm.preferred`, et les clés d'expansion `S.ex` dérivées du nom.
- **`JSON.stringify(x)` injecté dans un attribut HTML `onclick="..."`** : les `"` produits par JSON cassent silencieusement l'attribut (handler jamais installé, aucune erreur console). Toujours wrapper : `onclick="fn(${esc(JSON.stringify(x))})"`. `esc()` transforme `"` → `&quot;`, le parseur HTML décode → la string JS arrive intacte.
- **`<input type="date">` + re-render sur `oninput`** : à chaque keystroke (chiffre du jour/mois/année), `oninput` se déclenche → si on re-render, le widget date du navigateur est réinitialisé entre deux chiffres et la saisie devient impossible. Toujours utiliser `onchange` (déclenché une fois la date complète, au blur). Pareil pour `type="time"` / `type="datetime-local"`.
- **Composant stateful + focus restore = boucle de re-init** : un composant qui (1) maintient un state global (ex. `plCombo={key,query}`), (2) ré-installe son focus en fin de `render()`, et (3) reset son state dans son handler `onfocus` → boucle infinie (re-render → focus restore → onfocus → reset state → re-render…). Garde-fou : l'opération d'**ouverture** doit être idempotente sur la même cible — `function open(key){if(state&&state.key===key)return; state={key,query:""}; reRender();}`. Sans ce guard, le `query` se vide à chaque keystroke ou la perf s'effondre.
- **Firebase v8** (pas v9 modulaire) — garder l'API `firebase.auth()`, `db.collection(...)`. Pas de `import`.
- **Connexion : popup partout, JAMAIS `signInWithRedirect` par défaut** (correctif août 2026). L'app est servie depuis `mhuur.github.io` alors que l'`authDomain` est `totolist-mhuur2.firebaseapp.com` : le flux redirect a besoin du stockage de ce domaine tiers, que les navigateurs **mobiles** bloquent (cookies tiers) → `getRedirectResult()` revient vide, `onAuthStateChanged` reçoit `null`, l'écran de connexion réapparaît et **la connexion boucle à l'infini sur mobile**. `doLogin()` utilise donc `signInWithPopup` sur tous les appareils, avec repli sur `signInWithRedirect` **uniquement** si le popup est bloqué (`auth/popup-blocked`, `auth/operation-not-supported-in-this-environment` — WebView in-app). Ne pas réintroduire de branche `isMobile → redirect`. Le `catch` de `getRedirectResult()` **affiche** l'erreur dans `#login-msg` (avant : avalée silencieusement, d'où un diagnostic impossible) — ne pas le revider. **Correctif structurel si le problème revient** : servir l'app depuis Firebase Hosting (`totolist-mhuur2.web.app`), où `authDomain` = domaine de l'app, ce qui supprime la dépendance au stockage tiers. **Écran de connexion différé (sept. 2026)** : `#login-screen` est masqué par style inline au chargement et n'apparaît que quand `onAuthStateChanged` a répondu `null` — avant, il flashait à chaque rechargement sur téléphone le temps que Firebase restaure la session. Un indice `localStorage["auth-hint"]` (posé à la connexion, retiré à la déconnexion) le fait afficher immédiatement pour un visiteur non connecté ; un petit `<script>` **séparé de l'init Firebase** (pour tourner même si le SDK n'a pas chargé) porte cette logique + un garde-fou à 8 s (`window.__authKnown`, ignoré en `__demoMode`). Ne pas remettre `display:flex` par défaut.
- **Scope Google Contacts (`GC_SCOPE`) demandé sur desktop seulement** : la sync CRM Fournisseurs est un usage desktop, et ce scope *sensible* déclenche 2 écrans de consentement supplémentaires (« Google n'a pas validé cette application », « … veut un accès supplémentaire »). Sur mobile, `gcSyncContacts()` retourne proprement `{ok:false,reason:"no-token"}` et les contacts déjà synchronisés restent lisibles (ils vivent dans `S.crm`, Firestore). Le token contacts est stocké **par appareil** (`localStorage["gc-tok"]`).
- Pas de `bundler`, pas de TypeScript : tout reste en JS plain dans la balise `<script>`.

## Ne pas toucher sans demande

- **Structure mono-fichier** : ne pas éclater `index.html` en modules.
- **`LICENSE`**.
- **Schéma de cache** `todolist-data-v3` : changer le suffixe casserait les caches existants des users.
- **Config Firebase** dans `index.html` (clé publique, restrictions côté Firebase).
- **Convention de noms courts** : ne pas "renommer pour la lisibilité" `S`, `rGT`, etc.
- **Migration Firebase v8 → v9 modulaire**.

# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.
