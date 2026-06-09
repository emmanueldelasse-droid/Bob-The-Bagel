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
- Dernière mise à jour : 2026-06-09
- Dernière IA : Claude (Sonnet 4.6)

## 2) RÉSUMÉ ULTRA-COURT
- Runtime réel : app statique `index.html` + modules JS ES6, **pas React**.
- Backend cible : Supabase comme **source de vérité unique**.
- État réel : login Supabase Auth (email ou pseudo) branché + 3 rôles opérationnels (Boss → cockpit, Manager → admin, Team BTB → select). Commandes, stock, chat branchés Supabase avec synchro live. Boutiques dynamiques via `A.shops`. Création de comptes depuis l'app admin. SQL à appliquer décrit dans `SUPABASE_SETUP.md`.

## 3) ÉTAT ACTUEL RÉEL
### Ce qui existe déjà
- Login Supabase Auth (email ou pseudo) + mode test (boutons Boss/Manager/Team BTB)
- 3 rôles : Boss (cockpit KPIs), Manager (admin), Team BTB (select boutiques)
- Cockpit Boss (`js/views/boss.js`) : KPIs, activité managers, audits, journal
- Sélection d'espace
- Vue boutique
- Vue cuisine
- Vue admin (Boss : panneau admin + cockpit)
- Création de comptes depuis l'app (admin/Boss) : nom, pseudo, email, mot de passe, rôle
- Commandes front
- Stock front
- Chat front (avec photos)
- Calendrier front
- Bannière admin
- Profil front
- Audit boutique (admin → onglet Audit : liste, création, sections propreté/stock/équipements/hygiène/service, photos par item + photo générale, score auto OK/KO/N/A)

### Ce qui est déjà branché côté Supabase
- Auth email / mot de passe branché côté front (`auth.loginEmail`)
- Login par pseudo via RPC `get_email_by_username` (SECURITY DEFINER)
- Accueil login : formulaire email/password en prod + boutons test Boss/Manager/Team BTB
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
- SQL `SUPABASE_SETUP.md` (sections 1, 1.bis, 2) pas encore appliqués en prod → login réel non fonctionnel
- Droits par boutique non réellement appliqués côté front (I1)
- Couches commandes/stock/chat encore à fiabiliser selon le vrai schéma Supabase en production
- Photos chat en mode test = data URL en mémoire (perdue au rechargement)
- Audits : table Supabase `audits` + bucket `audit-photos` non provisionnés côté base. En mode test, audits + photos restent locaux.
- PR #5 ouverte depuis 2026-04-24 (Manager rework + Supabase backend) — à valider ou fermer (peut être supersédée par PRs #12–#17)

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
- `js/views/boss.js`
- `js/views/chat.js`
- `js/views/audit.js`
- `SUPABASE_SETUP.md`

## 7) PROCHAINE ACTION UNIQUE
**NEXT_ACTION** : appliquer les SQL de `SUPABASE_SETUP.md` (sections 1, 1.bis, 2) dans le SQL Editor Supabase pour activer le login réel (email + pseudo), puis tester le parcours complet Boss → Manager → Team BTB en prod.

## 8) BLOCAGES / RISQUES
- App encore hybride = comportement non totalement fiable en multi-utilisateur réel
- Mapping Supabase encore partiellement défensif car schéma distant pas encore totalement reflété dans le front
- Faux sentiment de “fini” sur admin / calendrier / photos chat
- Référentiel visuel ancien possiblement contradictoire avec le runtime actuel
- ~~La clé Supabase front actuelle répond `Invalid API key`~~ → **RÉSOLU** (PR #15 mergée le 2026-04-26 : clé anon JWT correctement formée, tous les appels Supabase débloqués)

## 9) PLANNING D'AMÉLIORATION VIVANT
> À mettre à jour à chaque session. Garder court. Mettre un seul statut par ligne.
>
> Statuts autorisés : `TODO` / `DOING` / `DONE` / `BLOCKED` / `DECIDE`

| ID | Sujet | Statut | Priorité | Résultat attendu |
|----|-------|--------|----------|------------------|
| A1 | Corriger `README.md` | DONE | P0 | Repo cohérent avec le vrai projet |
| A2 | Garder `SESSION.md` compact et à jour | DOING | P0 | Reprise rapide inter-IA |
| B1 | Geler la base actuelle HTML/JS comme base officielle | DONE | P0 | Base HTML/JS stable, 3 rôles fonctionnels |
| C1 | Faire de Supabase la source de vérité unique | DOING | P0 | Fin du mix Supabase/localStorage |
| D1 | Reprendre `state.js` + boot + séparation UI/données métier | DOING | P0 | Noyau propre |
| E1 | Brancher les commandes réellement sur Supabase | DOING | P0 | Commandes cohérentes boutique/cuisine |
| F1 | Brancher le stock réellement sur Supabase | DOING | P0 | Stock partagé fiable |
| G1 | Login Supabase Auth + création de comptes depuis l'app | DOING | P0 | Front branché (PR #14 + #17), SQL SUPABASE_SETUP.md à appliquer en prod |
| H1 | Sortir les boutiques du hardcode `SHOPS` | DOING | P1 | Boutiques dynamiques |
| I1 | Appliquer les vrais droits par boutique | TODO | P1 | Accès filtrés correctement |
| J1 | Brancher le chat réellement sur Supabase | DONE | P1 | Messagerie multi-utilisateur réelle |
| K1 | Ajouter les photos dans le chat | DONE | P1 | Upload Supabase Storage en prod, data URL en test |
| L1 | Brancher le calendrier réellement sur Supabase | TODO | P1 | Calendrier partagé fiable |
| M1 | Nettoyer logs et traçabilité | TODO | P2 | Audit utile |
| N1 | Trancher l'identité visuelle cible officielle | DECIDE | P2 | Plus de contradiction design/référentiel |
| O1 | Supprimer les faux écrans “finis” | TODO | P1 | Produit plus honnête et plus propre |
| P1 | Ajouter des états loading/error visibles sur commandes/stock | DONE | P1 | UX plus fiable et moins trompeuse |
| Q1 | Section audit admin (propreté/stock/équipements/hygiène/service) | DOING | P1 | Manager peut auditer une boutique avec photos + score |
| R1 | Clôturer ou merger PR #5 (Manager rework) | DECIDE | P1 | Clarifier si supersédée par PRs #12–#17 |

## 10) DERNIÈRES DÉCISIONS VALIDÉES
- Runtime officiel de reprise = app actuelle HTML/JS modulaire
- Pas de réécriture React immédiate
- Supabase = cible unique pour la donnée métier
- Le planning ci-dessus est le backlog officiel à maintenir
- Le `README.md` doit rester aligné avec la réalité du projet
- Les commandes et le stock passent désormais par une couche Supabase défensive
- La fiabilité passe par la synchro live minimale et par des états UI visibles loading/error
- Le chat principal passe par Supabase avec conversations/messages réels, synchro live dédiée et runtime visuel
- Le rendu chat ne doit jamais injecter brut les champs texte ou URL issus de Supabase
- En mode test, commandes, stock ET chat fonctionnent localement (fallback silencieux)
- Les photos chat transitent par `uploadPhoto` (bucket `chat-photos`) en prod, data URL en test, limite 2 Mo
- Les boutiques exposées à l'UI viennent de `A.shops` ; le hardcode `SHOPS` reste en seed/fallback
- Audits : sections prédéfinies, items ok/nok/na, photos, score OK/KO auto, brouillon ou clôturé. Persistance locale + upsert Supabase en prod
- 3 rôles opérationnels : **Boss** → cockpit (`js/views/boss.js`), **Manager** → admin, **Team BTB** → select boutiques
- Login = formulaire email/password Supabase Auth en prod ; boutons test Boss/Manager/Team BTB toujours disponibles
- Login accepte un pseudo OU un email : RPC `get_email_by_username` (SECURITY DEFINER) résout l'email si pas de `@`
- Création de comptes depuis l'app (Boss/Manager) : `api.createUserAccount()` avec sauvegarde + restauration de la session admin
- Audit contextuel : onglet 🔍 Audit dans boutique (admin only), filtré sur `A.selShop` en contexte shop

## 11) DERNIÈRE SESSION
- Date : 2026-06-09 (routine automatique)
- IA : Claude (Sonnet 4.6)
- Fait : mise à jour SESSION.md — intégration des PRs #12–#17 mergées le 2026-04-26 mais absentes du précédent SESSION.md
- Fichiers modifiés : `SESSION.md`
- Points ouverts : appliquer SQL `SUPABASE_SETUP.md` en prod ; valider ou fermer PR #5 ; I1 (droits par boutique) ; L1 (calendrier Supabase)

### Session précédente (2026-04-26 — Claude Sonnet 4.6)
- Fait : 3 rôles Boss/Manager/Team BTB + cockpit Boss (`js/views/boss.js`) + login Supabase Auth email/password + création de comptes depuis l'app + login par pseudo OU email (RPC `get_email_by_username`) + correction clé anon Supabase (PR #15)
- Fichiers modifiés/créés : `js/views/boss.js`, `js/auth.js`, `js/api/supabase.js`, `js/views/login.js`, `js/views/admin.js`, `js/modules/admin.js`, `SUPABASE_SETUP.md`, `SESSION.md`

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
