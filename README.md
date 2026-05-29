# CTISeeker
Get info on threat for a company

## Veille Cyber consolidée (`index.html`)

Page HTML autonome qui agrège **les 10 flux RSS cybersécurité les plus intéressants**
et les affiche dans un fil unique, trié par date, avec la source de chaque article.

### Sources agrégées
1. The Hacker News
2. BleepingComputer
3. Krebs on Security
4. Dark Reading
5. SecurityWeek
6. The Record
7. Schneier on Security
8. SANS Internet Storm Center
9. CISA Advisories
10. CERT-FR (ANSSI)

### Fonctionnalités
- Consolidation et tri chronologique des articles
- Étiquette de **source** colorée sur chaque article
- Filtrage par source (chips cliquables)
- Recherche plein-texte dans les titres
- Bouton d'actualisation

### Utilisation
Ouvrez simplement `index.html` dans un navigateur, ou servez-le en local :
```bash
python3 -m http.server 8000
# puis ouvrez http://localhost:8000
```

> Les flux sont récupérés **côté navigateur** via un proxy CORS public
> ([allorigins.win](https://allorigins.win)) car les serveurs RSS n'autorisent
> pas les requêtes cross-origin directes. Aucune donnée n'est stockée côté serveur.
