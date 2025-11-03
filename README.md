# Budgee

Application web de gestion de budget personnel avec utilisateurs, comptes, transactions, catégories, statistiques, et traductions.


Développé par Antoine RICHARD

## Fonctionnalités principales front-end

- Thème clair/sombre
- Internationalisation (français / anglais)
- Responsive design (mobile / desktop)
- Statistiques mensuelles en temps réel (graphiques)
- Affichage des transactions récentes (tableau + cartes responsive)
- Page de profil (modification des infos, avatar, suppression)
- Formulaires sécurisés pour inscription, connexion, mise à jour

---

## Stack technique

### Frontend

- **Vite + React**
- **Axios**
- **Chart.js**
- **i18next** (traduction)

### Backend associé
Le dépôt du backend Express (API REST) est disponible ici :
[https://github.com/anto95240/Budgee-back.git](https://github.com/anto95240/Budgee-back.git)

---

## Installation

### Prérequis

- [Node.js ≥ 18](https://nodejs.org/)
- [MongoDB](https://www.mongodb.com/try/download/community) (local ou [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))

### Cloner le projet

```bash
git clone https://github.com/anto95240/Budgee-front.git
cd Budgee-front
```

```bash
npm install
```

Créer un fichier .env.local :
```bash
VITE_API_URL=http://localhost:5000
```

Démarrer le frontend :
```bash
npm run dev
```

# Auteur
Développé avec par Antoine RICHARD
