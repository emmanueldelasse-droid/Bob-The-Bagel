# SESSION — BOBtheBAGEL
> Fichier de continuité universel.
> À lire en premier dans toute nouvelle session IA.
> Objectif : reprise rapide avec un minimum de tokens.

---

## 1) IDENTITÉ
- Projet : BOBtheBAGEL
- Repo : `emmanueldelasse-droid/Bob-The-Bagel`
- Branche : `main`
- Déploiement : GitHub Pages
- Dernière mise à jour : 2026-06-08
- Dernière IA : Claude (Sonnet 4.6)

## 2) RÉSUMÉ ULTRA-COURT
- Runtime réel : app statique `index.html` + modules JS ES6, **pas React**.
- Backend cible : Supabase comme **source de vérité unique**.
- État réel : commandes, stock et chat sont branchés à Supabase avec hydratation, synchro live et états UI visibles ; en mode test local, tout retombe en local. Login par pseudo OU email (RPC Supabase `get_email_by_username`). Création de comptes inclut champ pseudo unique. 2 PRs ouvertes non mergées (#5 feature Manager, #10 Pages fix). Migration SQL `username`/`email` sur `profiles` + RPC non encore appliquée en prod.

## 3) ÉTAT ACTUEL RÉEL
### Ce qui existe déjà
- Login
- Sélection d'espace
- Vue boutique
- Vue cuisine
- Vue admin
- Commandes front
- Stock front
- Chat front
- Calendrier front
- Bannière admin
- Profil front
- Audit boutique (admin → onglet Audit : liste, création, sections propreté/stock/équipements/hygiène/service, photos par item + photo générale, score auto OK/KO/N/A)

### Ce qui est déjà branché côté Supabase
- Auth login mixte : pseudo OU email — RPC `get_email_by_username` (SECURITY DEFINER) résout le pseudo en email avant signIn
- Création de compte admin/boss : champs Nom + **Pseudo** + Email + Mot de passe + Rôle ; pseudo unique (index partiel `lower(username)`)
- Accueil login basculé en accès test direct par boutons Admin/User sans mot de passe
- Commandes et stock retombent en persistance locale en mode test si l'anon key front est invalide
- Profil utilisateur
- API : orders, shops, products, stock, messages, upload photo
- Realtime : orders, messages
- Hydratation des commandes au login / restore session
- Création et mises à jour principales de commandes via helpers Supabase avec mapping défensif
- Hydratation du stock au login / restore session
- Écritures de stock critiques via helpers Supabase (mise à jour stock, réception commande, réception fournisseur)
- Synchro live minimale commandes + stock démarrée au login / restore session et arrêtée au logout
- États visuels loading/error/sync ajoutés dans les vues boutique et cuisine pour commandes/stock
- Chat principal branché à Supabase : conversations + messages chargés au login / restore session, synchro live dédiée, runtime loading/error/sync dans la vue chat
- Chat en mode test : conversations/messages gardés en mémoire locale (conversation "general" auto-créée), envoi texte et photo en data URL, aucune tentative Supabase
- Photos chat : envoi branché via Supabase Storage (bucket `chat-photos`) avec fallback data URL en mode test, bouton 📎 dans la zone de saisie
- Boutiques hydratées via `loadShopsIntoState` : `A.shops = ld('sh', SHOPS)` au boot, remplacé par le résultat de `fetchShops()` en prod, fallback local en test ou si la requête échoue

### Ce qui reste faux / incomplet
- Calendrier encore local
- **Migration SQL non appliquée en prod** : colonnes `username` + `email` sur `profiles`, index `lower(username)`, RPC `get_email_by_username` (PR #17 mergée mais schéma Supabase pas à jour)
- Mot de passe profil/admin non réellement branché
- Droits par boutique non réellement appliqués côté front
- Admin ne gère pas encore ajout/suppression boutiques
- Couches commandes/stock/chat encore à fiabiliser selon le vrai schéma Supabase en production
- `A.shops` est rempli depuis Supabase mais l'admin ne propose pas encore de CRUD boutiques
- Photos chat en mode test = data URL en mémoire (perdue au rechargement)
- Audits : table Supabase `audits` attendue (id, shop_id, shop_name, auditor_id, auditor_name, status, note, photos jsonb, sections jsonb, score, created_at, completed_at) + bucket `audit-photos` ; non provisionnés côté base à date. En mode test, audits + photos restent locaux (localStorage + data URL).

## 4) STACK RÉELLE
- Frontend : HTML + CSS + JavaScript ES6 modulaire
- Entrée : `index.html`
- State : `js/state.js` (`A`)
- Router : `js/router.js`
- Backend : Supabase
- Auth : Supabase Auth
- Persistance actuelle : commandes + stock + chat principal branchés à Supabase, reste encore mixte avec `localStorage`

## 5) DÉCISION CADRE
- Ne **pas** lancer de réécriture React maintenant.
- Stabiliser la base actuelle d'abord.
- Problème principal : absence de source de vérité unique.
- Cible : Supabase = vérité métier unique.
- `localStorage` seulement pour préférences UI non critiques si utile.

## 6) FICHIERS CRITIQUES
- `index.html`
- `js/state.js`
- `js/router.js`
- `js/utils.js`
- `js/auth.js`
- `js/api/supabase.js`
- `js/modules/orders.js`
- `js/modules/stock.js`
- `js/modules/chat.js`
- `js/modules/admin.js`
- `js/modules/calendar.js`
- `js/modules/audit.js`
- `js/views/login.js`
- `js/views/select.js`
- `js/views/shop.js`
- `js/views/kitchen.js`
- `js/views/admin.js`
- `js/views/chat.js`
- `js/views/audit.js`

## 7) PROCHAINE ACTION UNIQUE
**NEXT_ACTION** : appliquer dans la console Supabase (SQL Editor) la migration de PR #17 — `ADD COLUMN username / email` sur `profiles`, index unique `lower(username)`, RPC `get_email_by_username` + `GRANT EXECUTE anon/authenticated` — pour que le login mixte pseudo/email fonctionne en prod. Puis provisionner `audits` + bucket `audit-photos`.

## 8) BLOCAGES / RISQUES
- App encore hybride = comportement non totalement fiable en multi-utilisateur réel
- Mapping Supabase encore partiellement défensif car schéma distant pas encore totalement reflété dans le front
- **2 PRs ouvertes** : PR #5 (rework Manager complet, backend planning/notifs/calendar — nécessite migration SQL `supabase/migrations/2026_04_24_bob_backend.sql`) et PR #10 (alignement GitHub Pages source → `main`). Les deux attendent décision merge/close.
- Migration PR #17 (`username`/`email` + RPC) non appliquée en prod → login mixte pseudo/email non fonctionnel sur GitHub Pages
- Faux sentiment de “fini” sur admin / calendrier / photos chat
- Référentiel visuel ancien possiblement contradictoire avec le runtime actuel
- ~~La clé Supabase front actuelle répond `Invalid API key`~~ → **RÉSOLU** (PR #15 mergée le 2026-04-26)

## 9) PLANNING D'AMÉLIORATION VIVANT
> À mettre à jour à chaque session. Garder court. Mettre un seul statut par ligne.
>
> Statuts autorisés : `TODO` / `DOING` / `DONE` / `BLOCKED` / `DECIDE`

| ID | Sujet | Statut | Priorité | Résultat attendu |
|----|-------|--------|----------|------------------|
| A1 | Corriger `README.md` | DONE | P0 | Repo cohérent avec le vrai projet |
| A2 | Garder `SESSION.md` compact et à jour | DOING | P0 | Reprise rapide inter-IA |
| B1 | Geler la base actuelle HTML/JS comme base officielle | TODO | P0 | Pas de réécriture prématurée |
| C1 | Faire de Supabase la source de vérité unique | DOING | P0 | Fin du mix Supabase/localStorage |
| D1 | Reprendre `state.js` + boot + séparation UI/données métier | DOING | P0 | Noyau propre |
| E1 | Brancher les commandes réellement sur Supabase | DOING | P0 | Commandes cohérentes boutique/cuisine |
| F1 | Brancher le stock réellement sur Supabase | DOING | P0 | Stock partagé fiable |
| G1 | Refaire l'admin utilisateurs avec vrai flux Supabase Auth | DOING | P0 | Création de comptes réellement utilisables |
| G2 | Appliquer migration SQL PR #17 (username/email/RPC) en prod | TODO | P0 | Login mixte pseudo/email fonctionnel en prod |
| H1 | Sortir les boutiques du hardcode `SHOPS` | DONE | P1 | Boutiques dynamiques |
| I1 | Appliquer les vrais droits par boutique | TODO | P1 | Accès filtrés correctement |
| J1 | Brancher le chat réellement sur Supabase | DONE | P1 | Messagerie multi-utilisateur réelle |
| K1 | Ajouter les photos dans le chat | DOING | P1 | Échange de photos opérationnel |
| L1 | Brancher le calendrier réellement sur Supabase | TODO | P1 | Calendrier partagé fiable |
| M1 | Nettoyer logs et traçabilité | TODO | P2 | Audit utile |
| N1 | Trancher l'identité visuelle cible officielle | DECIDE | P2 | Plus de contradiction design/référentiel |
| O1 | Supprimer les faux écrans “finis” | TODO | P1 | Produit plus honnête et plus propre |
| P1 | Ajouter des états loading/error visibles sur commandes/stock | DONE | P1 | UX plus fiable et moins trompeuse |
| Q1 | Section audit admin (propreté/stock/équipements/hygiène/service) | DOING | P1 | Manager peut auditer une boutique avec photos + score |
| R1 | Provisionner table `audits` + bucket `audit-photos` Supabase (RLS) | TODO | P1 | Audits persistants en prod |
| S1 | Évaluer PR #5 (Manager rework complet) — merger ou rebaser | TODO | P1 | Features planning/notifs/calendar disponibles ou backlog clair |
| T1 | Fermer ou merger PR #10 (alignement GitHub Pages source → main) | TODO | P2 | Pages aligné sur main |

## 10) DERNIÈRES DÉCISIONS VALIDÉES
- Runtime officiel de reprise = app actuelle HTML/JS modulaire
- Pas de réécriture React immédiate
- Supabase = cible unique pour la donnée métier
- Le planning ci-dessus est le backlog officiel à maintenir
- Le `README.md` doit rester aligné avec la réalité du projet
- Les commandes et le stock passent désormais par une couche Supabase défensive avant d'attaquer chat / admin / calendrier
- La fiabilité passe maintenant aussi par la synchro live minimale et par des états UI visibles loading/error
- Le chat principal passe désormais par Supabase avec conversations/messages réels, synchro live dédiée et runtime visuel
- Le rendu chat ne doit jamais injecter brut les champs texte ou URL issus de Supabase
- L'accueil login passe en mode test direct avec boutons Admin/User et persistance locale du profil choisi
- En mode test, commandes, stock ET chat doivent fonctionner localement si Supabase renvoie `Invalid API key`
- Les photos chat transitent par `uploadPhoto` (bucket `chat-photos`) en prod, et par data URL en mode test, avec une limite de 2 Mo côté front
- Les boutiques exposées à l'UI viennent de `A.shops` (hydraté via `loadShopsIntoState`) ; le hardcode `SHOPS` reste en seed/fallback uniquement dans `state.js` et `api/supabase.js`
- Audits boutique : section dédiée côté admin avec sections prédéfinies (propreté/stock/équipements/hygiène/service), items ok/nok/na + commentaire + photos multiples, photo générale, score OK/KO auto, brouillon ou clôturé. Persistance locale (`A.audits`, clé `au`), upsert Supabase `audits` en prod (fallback silencieux vers local si erreur)
- Rôle admin = superset du rôle user : au login, l'admin atterrit désormais sur la page `select` comme un user (accès boutiques + cuisine + chat + calendrier via les onglets) et dispose en plus d'un bouton "Panneau admin" rouge sur `select` qui mène à `bAdmin` (bannière, utilisateurs, produits, audit, logs)
- Audit contextuel : un onglet 🔍 Audit apparaît dans la vue boutique uniquement si l'utilisateur est admin. En contexte "shop" (`A.auditContext = 'shop'`), la liste est filtrée sur `A.selShop`, les filtres inter-boutiques sont masqués et le dropdown boutique de l'édition est remplacé par une puce figée. Le panneau admin garde la vue audit globale (`A.auditContext = 'admin'`) avec filtres + bouton par boutique.
- Login mixte pseudo OU email (PR #17) : champ unique "Pseudo ou email" — si `@` → signIn direct ; sinon → RPC `get_email_by_username` (SECURITY DEFINER) → signIn. Pseudo unique (2-30 chars, `a-z0-9._-`, index partiel `lower(username)`). Création de compte admin/boss inclut champ pseudo. **Migration SQL PR #17 à appliquer en prod avant usage.**

## 11) DERNIÈRE SESSION
- Date : 2026-06-08
- IA : Claude (Sonnet 4.6) — session de synchronisation SESSION.md (routine planifiée)
- Fait : mise à jour SESSION.md pour refléter PR #17 (mergée le 2026-04-26 après le dernier commit SESSION.md) ; aucun code modifié
- Fichiers modifiés : `SESSION.md`
- Points ouverts : migration SQL PR #17 à appliquer en prod ; PR #5 et PR #10 ouvertes à traiter ; audits table + bucket à provisionner

### Session précédente (2026-04-26 — Claude Sonnet 4.6)
- Fait : correction clé anon Supabase (PR #15) + login mixte pseudo/email + champ pseudo création de compte (PR #17 mergée le même jour après le commit SESSION.md)
- Fichiers modifiés : `js/api/supabase.js`, `js/auth.js`, `js/views/login.js`, `js/modules/admin.js`, `js/views/admin.js`, `js/state.js`, `SUPABASE_SETUP.md`, `SESSION.md`

### Session (2026-04-22 — Claude Opus 4.7)
- Fait : alignement du chat sur le mode test + photos chat (bouton 📎) + sortie des boutiques du hardcode `SHOPS` via `A.shops` hydraté par `loadShopsIntoState` + section Audit admin complète (module + vue + intégration onglet admin)
- Fichiers créés : `js/modules/audit.js`, `js/views/audit.js`

## 12) FORMAT OBLIGATOIRE POUR TOUTE IA
### Au démarrage
1. Lire ce fichier seulement en premier.
2. Résumer en 3 lignes max : projet / état / next action.
3. Ne pas inventer l'avancement.
4. Si l'utilisateur donne une nouvelle priorité, l'appliquer puis mettre à jour ce fichier à la fin.

### En fin de session
Mettre à jour uniquement ces blocs si nécessaire :
- `Dernière mise à jour`
- `Dernière IA`
- `Résumé ultra-court` si l'état réel change
- `État actuel réel` si quelque chose devient vrai ou faux
- `NEXT_ACTION`
- le tableau `PLANNING D'AMÉLIORATION VIVANT`
- `DERNIÈRES DÉCISIONS VALIDÉES`
- `DERNIÈRE SESSION`

### Règles d'écriture
- Écrire court, factuel, vérifié
- Pas de roman
- Pas de répétition
- Pas de blabla produit/marketing
- Pas de “fini” si la donnée métier est encore locale
- Une ligne backlog = un sujet clair
- Toujours faire évoluer les statuts du backlog au fur et à mesure

## 13) MINI-TEMPLATE DE MISE À JOUR
```md
- Dernière mise à jour : YYYY-MM-DD
- Dernière IA : NOM
- NEXT_ACTION : ...

| ID | Sujet | Statut | Priorité | Résultat attendu |
|----|-------|--------|----------|------------------|
| X1 | ... | DOING | P1 | ... |

- Dernières décisions validées : ...
- Dernière session : fait / fichiers modifiés / points ouverts
```
