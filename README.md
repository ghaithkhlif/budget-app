# Budget (Android)

App de budget hors-ligne. L'interface est dans `app/src/main/assets/index.html`,
emballée dans une WebView. Les données restent sur le téléphone.

## Obtenir l'APK sans rien installer (GitHub Actions)
1. Crée un dépôt GitHub vide (privé si tu veux), puis envoie ce dossier :
   `git init && git add . && git commit -m "Budget" && git branch -M main`
   `git remote add origin https://github.com/<toi>/budget.git && git push -u origin main`
   (ou glisse-dépose les fichiers dans l'interface web de GitHub, dossier `.github` compris).
2. Onglet **Actions** → le workflow « Build APK » se lance tout seul (~3 min).
3. Ouvre l'exécution terminée → section **Artifacts** → télécharge `Budget-apk` (un zip contenant `app-debug.apk`).
4. Sur le téléphone : ouvre l'APK, autorise « Installer des applis inconnues » pour ton navigateur / gestionnaire de fichiers.

## Ou avec Android Studio
Ouvre le dossier → Build → Build APK(s).

## Modifier l'app
Édite `assets/index.html`, pousse sur GitHub, un nouvel APK est construit.
Garde le même `applicationId` pour mettre à jour sans perdre tes données.
