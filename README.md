# Soldium Dashboard — Back-office d'une boutique SMM sur Telegram

> Le back-office FastAPI qui pilote toute l'activité Soldium : un **catalogue de services en arborescence de profondeur illimitée** avec workflow de publication, association multi-fournisseurs, dépôts et retraits, commandes, tâches récurrentes, diffusions, analyses financières et alertes automatiques.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Jinja2](https://img.shields.io/badge/Jinja2-B41717?logo=jinja&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-aiosqlite-003B57?logo=sqlite&logoColor=white)
![Tests](https://img.shields.io/badge/tests-560%2B-brightgreen?logo=pytest)
![Endpoints](https://img.shields.io/badge/endpoints%20API-130%2B-blue)

Fait partie de la plateforme **Soldium** :
[🤖 Bot](https://github.com/anasselmouman/soldium-bot) ·
[🛠 Tableau de bord](https://github.com/anasselmouman/soldium-dashboard) ·
[🌐 Site vitrine](https://github.com/anasselmouman/soldium-landing) ([en ligne](https://soldium-landing.vercel.app))

---

## Captures d'écran

![Arborescence du catalogue](docs/screenshots/catalog-tree.jpg)
*Gestion de l'arborescence du catalogue : rubriques et services imbriqués, avec le panneau d'actions (modifier, déplacer, monter / descendre, archiver).*

| Alertes système | Analyses financières |
|:---:|:---:|
| <img src="docs/screenshots/alerts.jpg" alt="Alertes système"/> | <img src="docs/screenshots/analytics.jpg" alt="Analyses financières"/> |

*L'interface d'administration est en arabe (RTL).*

## En bref

| | |
|---|---|
| **20+ pages d'administration** | catalogue, commandes, utilisateurs, dépôts, retraits, fournisseurs, analyses, diffusions… |
| **130+ endpoints REST** | répartis en 17 routers FastAPI |
| **560+ tests automatisés** | règles du catalogue, flux financiers, migrations, alertes |
| **Base de données partagée** | le [bot Telegram](https://github.com/anasselmouman/soldium-bot) lit ce que ce tableau de bord publie |

---

## ⭐ Le moteur de catalogue

Le cœur du projet. Les services ne sont pas rangés dans une liste figée *plateforme → catégorie → service* : ils vivent dans une **arborescence de profondeur illimitée**, où l'administrateur crée autant de rubriques et sous-rubriques qu'il le souhaite et place les services à n'importe quel niveau.

*Exemple de structure :*

```
📁 Instagram
├── 📁 Abonnés
│   ├── 📁 Abonnés arabes
│   │   ├── 🛒 Abonnés — comptes réels       (par 1000 · 25.00 MAD)
│   │   └── 🛒 Abonnés — sans recharge       (par 1000 · 12.00 MAD)
│   └── 🛒 Abonnés — monde                   (par 1000 ·  9.00 MAD)
├── 📁 Reels
│   └── 📁 Vues
│       └── 📁 Livraison rapide
│           └── 🛒 Vues Reels — instantané   (par 1000 ·  1.50 MAD)
📁 TikTok
└── …
```

### Modélisation de l'arborescence

- Les **rubriques (nœuds)** et les **services** sont des entités distinctes, placées dans l'arbre via une seule table `entries` (`parent_entry_id` + `sort_order`). Une contrainte `CHECK` garantit que chaque entrée est *soit* une rubrique, *soit* un service.
- Les requêtes sur les ancêtres et descendants alimentent le fil d'Ariane, le filtrage d'une branche entière et le déplacement de sous-arbres.
- Sécurité structurelle : les contrôles d'emplacement détectent les **cycles** et les **chaînes d'ancêtres rompues** avant que quoi que ce soit n'atteigne les clients.

### Gestion de l'arborescence (interface admin)

- Créer, renommer, archiver et **déplacer** rubriques et services n'importe où dans l'arbre ; **réordonner** les éléments d'un même niveau.
- Rechercher et filtrer les services par branche, statut ou fournisseur.
- **Aperçu avant suppression** — montre l'impact d'une suppression avant de l'exécuter ; archivage / restauration pour ne perdre aucune donnée.
- Panneau d'inspection latéral avec onglets : détails, prix, source fournisseur, conformité et historique.

### Modèle de service

Chaque service possède son propre profil commercial :

- **Type** (abonnés, likes, vues, commentaires, partages, enregistrements, membres, spectateurs en direct…)
- **Mode de commande** — à la quantité ou en pack fixe, avec quantité min / max
- **Mode de tarification** — pour 1000, à l'unité ou pack fixe ; montants stockés en **millimes entiers** pour éviter les erreurs de virgule flottante
- **Exécution** — automatique via un fournisseur, ou manuelle par un administrateur
- **Politique de cible** — type de lien que le client doit fournir (profil, publication, vidéo…)

### Du brouillon au client : le pipeline de publication

```mermaid
flowchart LR
    D[Service brouillon] --> R{Contrôles de conformité}
    R -- échec --> D
    R -- succès --> P[Publication<br/>instantané immuable]
    P --> S[Projection boutique]
    S --> B[Bot Telegram]
    P -. dépublication .-> X[Masqué aux clients]
```

- **7 contrôles de conformité** avant publication : informations de base, emplacement dans l'arbre, profil commercial, source fournisseur, prix, politique de cible, mode d'exécution.
- **Aperçu de publication** montrant exactement ce que verront les clients.
- La publication enregistre un **instantané immuable** (nom, prix, limites, fournisseur, chemin complet, empreinte du contenu). Les clients ne voient que les services publiés, placés selon leur chemin publié : l'administrateur peut donc remanier l'arborescence **sans casser la boutique** jusqu'à la prochaine publication.
- **Historique complet des publications** (publication / dépublication).

### Historique des prix et des fournisseurs

- Un changement de prix n'écrase jamais l'ancien : celui-ci devient *historique* avec sa période de validité, ce qui donne un **historique des prix** complet.
- Chaque service a une seule **source d'exécution** active (fournisseur + compte + identifiant du service chez le fournisseur). Changer de fournisseur conserve l'ancienne source dans l'historique et écrit un **événement d'audit en ajout seul** (qui, quand, de quoi, vers quoi).

### Découverte et association des fournisseurs

- Prendre un **instantané** du catalogue de chaque fournisseur (un échec de récupération n'est jamais traité comme un catalogue vide).
- **Examiner** les services des fournisseurs, les **associer** aux services Soldium, prévisualiser l'effet d'une association, puis l'appliquer ou la retirer — avec historique.
- Plusieurs services Soldium peuvent partager le même service fournisseur.

---

## Autres modules

| Module | Rôle |
|---|---|
| 👥 **Utilisateurs** | Recherche, profil complet avec journal d'activité, ajustement du solde, changement de niveau de parrainage |
| 💳 **Dépôts** | File des dépôts en attente — valider / refuser ; solde crédité de façon atomique et client notifié sur Telegram |
| 💸 **Retraits** | Valider / refuser les retraits (parrainage et solde) |
| 📦 **Commandes** | Consulter et filtrer toutes les commandes, corriger les statuts |
| ✋ **Commandes manuelles** | File des services exécutés à la main : terminer, refuser (avec remboursement) ou notifier le client |
| 🔁 **Commandes planifiées** | Commandes récurrentes tous les *N* jours, avec **quantité aléatoire** optionnelle dans une plage ; pause, reprise, exécution immédiate, historique des exécutions |
| 🔌 **Fournisseurs** | Enregistrer plusieurs fournisseurs SMM et comptes, consulter les soldes |
| 📣 **Diffusions** | Envoyer un message à tous ou à des utilisateurs choisis, envoi parallèle suivi sous forme de tâches, suppression automatique optionnelle, **annonces temporaires** affichées à chaque `/start` tant qu'elles sont actives |
| 📊 **Analyses** | Flux de trésorerie, répartition par moyen de paiement, bénéfice net quotidien (ventes − coût fournisseur − coût parrainage), statuts des commandes, **liquidité** (dépôts, retraits, engagements, trésorerie disponible), meilleurs services et clients |
| 🚨 **Alertes** | Analyse en arrière-plan : commandes bloquées, commandes soumises sans suivi, anciennes commandes manuelles, dépôts / retraits en attente, solde fournisseur bas, prix obsolètes, services à faible marge — avec niveaux de gravité et alertes Telegram optionnelles |
| 🔔 **Notifications** | Centre de notifications admin avec statut lu / non lu |
| 🔐 **Authentification** | Connexion par cookies de session signés HMAC et « se souvenir de moi », appliquée par un middleware |

## Architecture

```mermaid
flowchart LR
    Admin((Administrateur)) --> W[Interface web<br/>Jinja2 + JS]
    W --> API[Routers FastAPI]
    API --> CC[catalog_core]
    API --> DB[(SQLite partagée)]
    CC --> DB
    API --> P[API fournisseurs SMM]
    API -. notifie .-> T[API Telegram Bot]
    Bot[Soldium Bot] <--> DB
```

```
soldium-dashboard/
├── main.py          # Application FastAPI, tâches de fond, health check
├── routers/         # API REST + pages web
├── catalog_core/    # Domaine catalogue : arbre, prix, publication, fournisseurs
├── middleware/      # Middleware d'authentification
├── services/        # Registre et synchro des fournisseurs
├── templates/       # Pages Jinja2
├── static/          # JS et images
└── tests/           # 560+ tests pytest
```

### Points techniques marquants

- **Migration du catalogue sans interruption** — l'ancien catalogue plat a été migré vers le nouveau moteur arborescent par étapes : import à blanc protégé en lecture seule, rapports de réconciliation, comparaison « shadow » des deux boutiques, contrôles de parité côté client, pilote contrôlé, retour arrière répété, puis bascule derrière un feature flag.
- **Garanties au niveau de la base** — contraintes `CHECK`, clés étrangères et index uniques partiels imposent des états valides (exactement un prix actif et une source fournisseur active par service, types d'entrée valides, chaque rubrique / service placé une seule fois).
- **Contrat de base partagée** avec le bot, vérifié par des contrôles de schéma au démarrage et des verrous de migration inter-processus.
- **Erreurs API claires** — les erreurs de validation et les conflits en base sont traduits en codes HTTP pertinents (ex. 409) et affichés dans l'interface.

## Stack technique

| Domaine | Outils |
|---|---|
| Backend | Python 3.12, FastAPI, Uvicorn, asyncio |
| Frontend | Templates Jinja2, JavaScript natif |
| Données | SQLite via aiosqlite |
| Intégrations | API REST des fournisseurs SMM, API Telegram Bot (aiohttp) |
| Tests | pytest |

## Démarrage

```bash
git clone https://github.com/anasselmouman/soldium-dashboard.git
cd soldium-dashboard
python -m venv .venv
.venv\Scripts\activate        # Windows  (Linux/macOS : source .venv/bin/activate)
pip install -r requirements.txt
cp .env.example .env          # définir ADMIN_USERNAME, ADMIN_PASSWORD, SECRET_KEY, SOLDIUM_DB_PATH
uvicorn main:app --reload
```

Ouvrez <http://localhost:8000> et connectez-vous. `SOLDIUM_DB_PATH` doit pointer vers la base du bot afin que les deux applications partagent les mêmes données.

## Tests

```bash
pytest
```

## Auteur

**Anass El Mouman** — [GitHub](https://github.com/anasselmouman)
