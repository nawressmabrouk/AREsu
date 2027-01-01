# Lancer AREsu sur votre PC : guide pas à pas

Ce guide part d'un PC Windows sans aucun outil installé et va jusqu'à une copie de
la plateforme de réservation qui fonctionne. La première fois, comptez 30 à 45
minutes, surtout pour les téléchargements.

À la fin, vous aurez :

| Élément | Adresse | Rôle |
|---|---|---|
| Site web | http://localhost:4200 | L'interface Angular, utilisée dans le navigateur |
| API | http://localhost:8080 | Le backend Spring Boot |
| Base de données | localhost:27017 | MongoDB, exécutée dans Docker |

Toutes les commandes se tapent dans **Windows PowerShell** (menu Démarrer → tapez
`PowerShell`). Copiez chaque bloc, collez-le, puis appuyez sur Entrée.

---

## Étape 1 : installer les outils (une seule fois)

Ouvrez PowerShell et exécutez :

```powershell
winget install --id Git.Git -e
winget install --id Microsoft.OpenJDK.21 -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id Docker.DockerDesktop -e
```

Ensuite :

1. **Redémarrez le PC.** Docker Desktop en a besoin, et les nouvelles commandes
   deviennent disponibles.
2. Lancez **Docker Desktop** depuis le menu Démarrer, acceptez les conditions, puis
   attendez qu'il affiche *Engine running*. Vous pouvez ignorer la connexion au compte.
3. Ouvrez une **nouvelle** fenêtre PowerShell et vérifiez les versions :

```powershell
git --version      # n'importe quelle version
java -version      # doit indiquer 21
node -v            # v20 ou v22
docker --version   # n'importe quelle version
```

Si `java -version` n'indique pas 21, voir [Dépannage](#dépannage).

---

## Étape 2 : récupérer le code

```powershell
cd $HOME\Documents
git clone https://github.com/nawressmabrouk/AREsu.git
cd AREsu
```


> Si le dépôt est privé, Git ouvre une fenêtre de connexion GitHub. Utilisez un
> compte qui a reçu l'accès au dépôt.

---

## Étape 3 : créer le fichier de configuration

Le backend lit ses paramètres dans un fichier nommé `.env`. Git ne le fournit pas,
car il contient des mots de passe. Créez-le à partir du modèle :

```powershell
cd reservation-app
Copy-Item .env.example .env
```

### 3a. Générer une clé de sécurité

Cette commande affiche une longue chaîne aléatoire :

```powershell
$b = New-Object byte[] 64; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); [Convert]::ToBase64String($b)
```

Copiez la valeur affichée.

### 3b. Remplir `.env`

```powershell
notepad .env
```

Remplissez ces trois lignes et ne touchez pas aux autres. Celles qui commencent par
`#` sont des options désactivées :

```ini
JWT_SECRET=<collez la valeur de l'étape 3a>
ADMIN_USERNAME=<votre adresse e-mail : ce sera votre identifiant>
ADMIN_PASSWORD=<un mot de passe solide>
```

- `ADMIN_USERNAME` et `ADMIN_PASSWORD` créent le **premier compte super-admin** au
  premier démarrage du backend. Il n'existe aucun identifiant par défaut.
- Le mot de passe doit contenir **au moins 12 caractères** et 3 de ces 4 types :
  minuscule, majuscule, chiffre, symbole (par exemple `Sousse-Reserv2026!`). S'il est
  trop faible, le backend refuse de démarrer.

Enregistrez et fermez le Bloc-notes.

---

## Étape 4 : démarrer la base de données

Depuis le dossier `AREsu` (un niveau au-dessus) :

```powershell
cd ..
docker compose up -d
```

La première fois, cette commande télécharge MongoDB (environ 1 minute). Docker
Desktop doit être lancé. Les données sont conservées d'un redémarrage à l'autre.

---

## Étape 5 : démarrer le backend

```powershell
cd reservation-app
.\mvnw.cmd spring-boot:run
```

Le premier démarrage télécharge les bibliothèques Java et prend 3 à 5 minutes. Le
backend est prêt quand le journal affiche :

```
Started ReservationAppApplication
```

Après cette ligne, quelques lignes indiquent que les **e-mails**, **Google Calendar**
et le **chatbot** sont désactivés. C'est normal (voir
[Fonctionnalités optionnelles](#fonctionnalités-optionnelles)).

**Laissez cette fenêtre ouverte.** La fermer arrête le backend.

---

## Étape 6 : démarrer le site web

Ouvrez une **deuxième** fenêtre PowerShell :

```powershell
cd $HOME\Documents\AREsu\reservationApp-ui
npm install
npm start
```

`npm install` prend quelques minutes la première fois. Les lignes `npm warn` peuvent
être ignorées. Le site est prêt quand vous voyez `Local: http://localhost:4200/`.

**Laissez aussi cette fenêtre ouverte.**

---

## Étape 7 : se connecter

1. Ouvrez **http://localhost:4200** dans Chrome, Edge ou Firefox.
2. Connectez-vous avec les valeurs `ADMIN_USERNAME` et `ADMIN_PASSWORD` de `.env`.
3. Vous arrivez sur le tableau de bord super-admin. De là, créez un établissement,
   ses espaces et les comptes utilisateurs.

Par sécurité, une fois la première connexion réussie, vous pouvez supprimer la ligne
`ADMIN_PASSWORD` de `.env`. Le compte existe déjà et n'est pas affecté.

---

## Les jours suivants

L'installation initiale est terminée. Pour relancer l'application :

1. Lancez **Docker Desktop** (le conteneur de la base de données démarre avec lui).
2. Fenêtre PowerShell 1 :
   ```powershell
   cd $HOME\Documents\AREsu\reservation-app
   .\mvnw.cmd spring-boot:run
   ```
3. Fenêtre PowerShell 2 :
   ```powershell
   cd $HOME\Documents\AREsu\reservationApp-ui
   npm start
   ```
4. Ouvrez http://localhost:4200.

Pour arrêter : appuyez sur `Ctrl + C` dans les deux fenêtres. Pour arrêter aussi la
base de données, exécutez `docker compose down` dans le dossier `AREsu`.

Pour récupérer la dernière version du code :

```powershell
cd $HOME\Documents\AREsu
git pull
cd reservationApp-ui
npm install
```

---

## Fonctionnalités optionnelles

L'application fonctionne entièrement sans elles. Chaque fonctionnalité reste
simplement désactivée tant qu'elle n'est pas configurée.

### E-mails (activation de compte, réinitialisation du mot de passe, notifications)

Sans e-mail, les liens d'activation et de réinitialisation sont **affichés dans la
fenêtre du backend** au lieu d'être envoyés. Copiez-les de là dans le navigateur.

Pour activer les e-mails, ajoutez dans `.env` une adresse Gmail et un **mot de passe
d'application** Gmail (compte Google → Sécurité → Validation en deux étapes → Mots de
passe des applications) :

```ini
MAIL_USERNAME=compte@gmail.com
MAIL_PASSWORD=<16 lettres, sans espaces>
```

Puis redémarrez le backend.

> **Un compte Gmail du projet vous a été transmis ?** Son mot de passe habituel ne
> fonctionne pas dans `MAIL_PASSWORD` : Gmail exige le mot de passe d'application de
> 16 lettres. Ce compte n'est pas non plus un identifiant du site : pour vous
> connecter, utilisez `ADMIN_USERNAME` et `ADMIN_PASSWORD` (étape 7).

### Synchronisation Google Calendar

Elle nécessite le fichier de clé du compte de service Google, `service-account.json`.
Ce fichier est secret et **n'est pas** dans le dépôt Git. Récupérez-le directement
auprès de la développeuse ou du développeur, sur une clé USB ou par un canal sécurisé,
pas par e-mail ni par messagerie. Placez-le ici :

```
AREsu\reservation-app\secrets\service-account.json
```

Créez le dossier `secrets` s'il n'existe pas, puis redémarrez le backend.

### Chatbot

Installez Python 3.12, puis les paquets du chatbot :

```powershell
winget install --id Python.Python.3.12 -e
cd $HOME\Documents\AREsu\reservation-app
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
"Comment réserver une salle ?" | .\.venv\Scripts\python.exe ask_bot.py --stdin
```

La dernière commande télécharge le modèle de langage (environ 470 Mo) et vérifie
qu'il répond. Redémarrez ensuite le backend. Chaque réponse du chat prend alors
environ 10 à 15 secondes.

---

## Dépannage

| Problème | Solution |
|---|---|
| `JAVA_HOME is not defined correctly`, ou `java -version` n'indique pas 21 | Fermez et rouvrez PowerShell. Si le problème persiste : `$env:JAVA_HOME = Split-Path (Split-Path (Get-Command java).Source)` puis réessayez. |
| `docker compose` échoue / « cannot connect to the Docker daemon » | Docker Desktop n'est pas lancé. Lancez-le et attendez *Engine running*. |
| Le backend s'arrête juste après le démarrage | Lisez les dernières lignes de son journal. Un `JWT_SECRET` ou un `ADMIN_PASSWORD` manquant ou trop faible y est signalé, en français, avec la solution. |
| Le backend s'arrête avec `For input string: ""` | Une ligne de `.env` est restée vide, par exemple `JWT_EXPIRATION_MS=`. Ajoutez `#` au début de cette ligne ou supprimez-la. |
| Le journal du backend affiche des erreurs de timeout MongoDB | La base de données n'est pas lancée : `docker compose up -d` depuis le dossier `AREsu`. |
| « Port 8080 (ou 4200) already in use » | Un autre programme utilise le port. Fermez-le ou redémarrez le PC. |
| Le site s'ouvre mais la connexion échoue avec une erreur réseau | Le backend (fenêtre 1) n'est pas lancé ou n'a pas fini de démarrer. |
| `npm` ou `mvnw.cmd` « n'est pas reconnu » | Fermez et rouvrez PowerShell après l'installation, et vérifiez que vous êtes dans le bon dossier (`reservationApp-ui` pour npm, `reservation-app` pour mvnw). |
| PowerShell indique que l'exécution de scripts est désactivée (`npm.ps1`) | Exécutez une fois : `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` et répondez `O` (ou `Y`). |

Plus de détails techniques dans [README.md](README.md) (en anglais).
