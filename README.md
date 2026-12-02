# Station RFID

Station de suivi d'assiduité par badge. Un ESP32 lit les badges des étudiants, les présences sont enregistrées dans un Google Sheet, et une page web permet de suivre les passages et de gérer la liste des étudiants à distance.

Page d'administration : <https://lumiereags.github.io/station-rfid/>

## Fonctionnement

```
                         Wi-Fi
ESP32 + PN532 + écran ─────────────┐
                                   ▼
Navigateur ──▶ GitHub Pages    Apps Script (API) ──▶ Google Sheet
   (index.html)    │                  ▲
                   └──── fetch() ─────┘
```

- **ESP32** : lit l'UID du badge (lecteur PN532 en SPI), affiche le résultat sur un écran TFT ILI9341, envoie le passage à l'API et télécharge la liste des étudiants autorisés.
- **Apps Script** : seule brique qui lit et écrit dans le Sheet. Elle vérifie les secrets, horodate les passages et répond à l'ESP32 comme à la page.
- **Google Sheet** : unique stockage des données, deux onglets (voir plus bas).
- **Page web** : interface d'administration, hébergée sur GitHub Pages (fichier statique). Elle ne parle jamais directement au Sheet.

## Contenu du dépôt

| Fichier | Rôle |


## Données

Le Sheet contient deux onglets, créés automatiquement par la fonction `initialiser()` :

| Onglet | Colonnes |
|---|---|
| `Etudiants` | UID (hexadécimal, sans espaces) · Nom |
| `Presences` | Horodatage · UID · Nom · Statut (`Présent` ou `Inconnu`) |

Un badge absent de la liste est quand même enregistré dans `Presences` avec le statut `Inconnu`, ce qui permet de le repérer et de l'ajouter depuis la page.

## Mise en place

### 1. API Apps Script

1. Créer un Google Sheet, puis **Extensions → Apps Script**.
2. Remplacer le contenu de `Code.gs` par celui du dépôt, puis enregistrer.
3. Lancer la fonction `initialiser()` une fois et autoriser l'accès. Le journal d'exécution affiche deux secrets générés au hasard :
   - `DEVICE_KEY` : clé de l'ESP32 ;
   - `ADMIN_PASSWORD` : mot de passe de la page d'administration.

   Les noter dans un endroit privé. Ils sont modifiables dans **Paramètres du projet → Propriétés du script**.
4. **Déployer → Nouveau déploiement → Application Web**, avec :
   - Exécuter en tant que : **Moi** ;
   - Qui a accès : **Tout le monde**.
5. Copier l'URL du déploiement (elle se termine par `/exec`). Test : `<URL>?action=ping` doit afficher `{"ok":true}`.

Après toute modification de `Code.gs`, il faut redéployer avec **Gérer les déploiements → Modifier → Nouvelle version** pour que l'URL serve le nouveau code.

### 2. Page d'administration

1. Dans `index.html`, vérifier que la constante `API_URL` contient l'URL du déploiement.
2. Publier le dépôt avec GitHub Pages : **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
3. Ouvrir la page et se connecter avec `ADMIN_PASSWORD`.

### 3. Firmware ESP32

 **exclu du dépôt** (`.gitignore`).

Le Wi-Fi doit être un réseau simple (WPA2 personnel ou partage de connexion d'un téléphone). Les réseaux avec portail d'authentification ou eduroam ne conviennent pas.

## Câblage du lecteur PN532 (SPI)

Cavaliers de la carte : **SEL0 = OFF, SEL1 = ON** (mode SPI).

| PN532 | ESP32 |
|---|---|
| 3.3V | 3V3 |
| GND | GND |
| SCK | GPIO 18 |
| MISO | GPIO 19 |
| MOSI/SDA/TX | GPIO 23 |
| SSEL/SCL/RX | GPIO 5 |

Les broches IRQ, RSTPD_N et RSTOUT_N ne sont pas utilisées. L'écran TFT partage le même bus SPI, avec ses propres broches CS, DC et RST (voir le firmware). Bibliothèques Arduino : `Adafruit PN532`, `Adafruit BusIO`, `Adafruit GFX`, `Adafruit ILI9341`.

## API

Toutes les requêtes sont des `POST` vers l'URL `/exec`, avec un corps JSON envoyé en `Content-Type: text/plain` (cela évite la requête préalable CORS, que Apps Script ne sait pas traiter). Chaque réponse est un JSON avec `ok: true` ou `ok: false` et un champ `erreur`.

| Action | Secret | Paramètres | Réponse |
|---|---|---|---|
| `badge` | `cle` | `uid` | `connu`, `nom` |
| `etudiants` | `cle` ou `mdp` | — | `etudiants: [{uid, nom}]` |
| `ajouter` | `mdp` | `uid`, `nom` | — |
| `retirer` | `mdp` | `uid` | — |
| `presences` | `mdp` | `limite` (100 par défaut, 1000 max) | `presences: [{horodatage, uid, nom, statut}]`, du plus récent au plus ancien |

Deux requêtes `GET` existent aussi : `?action=ping` (test) et `?action=etudiants&cle=<DEVICE_KEY>` (pour l'ESP32).

Exemple :

```js
await fetch(API_URL, {
  method: "POST",
  headers: { "Content-Type": "text/plain" },
  body: JSON.stringify({ action: "badge", cle: "<DEVICE_KEY>", uid: "04 A5 90 5A 42 14 90" })
}).then(r => r.json());
// {"ok":true,"connu":true,"nom":"..."}
```

Les UID sont normalisés côté serveur : `04 a5 90`, `04:A5:90` et `04A590` désignent le même badge.

## Sécurité

- Les deux secrets sont stockés dans les propriétés du script, jamais dans le code ni dans le dépôt.
- La clé `DEVICE_KEY` permet seulement de déclarer un badge et de lire la liste. Les opérations d'administration exigent `ADMIN_PASSWORD`.
- La page garde le mot de passe en mémoire uniquement : il est redemandé à chaque rechargement.
- Le dépôt est public et l'URL de l'API y figure : la protection repose entièrement sur les secrets. Garder des valeurs longues et aléatoires, et ne pas les partager.
