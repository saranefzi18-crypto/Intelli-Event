# 🎭 Intelli-Event – Plateforme de Gestion des Événements Culturels

**Intelli-Event** est une application web dédiée à la gestion et à la découverte des événements culturels. Elle permet de centraliser la création, la gestion, la promotion et la participation aux événements au sein d'une seule plateforme.

Le projet vise à faciliter le travail des organisateurs, améliorer la visibilité des événements et offrir aux participants une expérience simple et intuitive.

---

## 📌 1. Contexte du projet

La gestion des événements culturels nécessite une bonne organisation entre les organisateurs, les participants et les administrateurs.

Intelli-Event propose une solution web permettant de simplifier cette gestion grâce à une plateforme centralisée qui facilite la publication des événements, la gestion des réservations et les interactions entre les utilisateurs.

## 🎯 2. Objectifs

- Centraliser les événements culturels dans une seule plateforme.
- Faciliter la création et la gestion des événements.
- Améliorer la visibilité des manifestations culturelles.
- Simplifier les réservations et le suivi des participants.
- Assurer une meilleure gestion des utilisateurs.
- Offrir une expérience utilisateur simple et agréable.

## 👥 3. Acteurs de l'application

### 👨‍💼 Administrateur
- Gérer les comptes utilisateurs.
- Consulter les événements.
- Valider ou modifier le statut des événements.
- Gérer les catégories.
- Consulter et modérer les commentaires.

### 🎪 Organisateur
- Créer des événements.
- Modifier et supprimer ses événements.
- Consulter la liste de ses événements.
- Consulter les réservations liées à ses événements.
- Suivre le statut de ses événements.

### 🙋 Participant
- Créer un compte et se connecter.
- Consulter les événements disponibles.
- Consulter les détails d'un événement.
- Réserver des places.
- Ajouter des commentaires.
- Gérer son profil.

## ⚙️ 4. Fonctionnalités

Les fonctionnalités sont développées progressivement.

### Fonctionnalités actuellement développées
- Authentification et inscription.
- Gestion des utilisateurs selon leurs rôles.
- Gestion des événements : ajout, modification, suppression et consultation.
- Gestion des catégories.
- Gestion des réservations.
- Gestion des commentaires.
- Gestion des statuts des événements et des comptes.
- Gestion et modification du profil utilisateur.

### Améliorations prévues
- Recherche avancée avec filtres (date, catégorie et lieu).
- Achat de billets en ligne et intégration d'un système de paiement.
- Consultation des statistiques et tableaux de bord.
- Système de notifications.
- Notation des événements.
- Partage des événements sur les réseaux sociaux.
- Gestion des événements sauvegardés.
- Amélioration de l'interface utilisateur et de l'expérience mobile.

## 🛠️ 5. Technologies utilisées

### Frontend
- Angular
- TypeScript
- HTML5
- CSS3
- Bootstrap (si utilisé dans l'interface)

### Backend
- Node.js
- Express.js
- MySQL2
- JSON Web Token (JWT)
- Bcrypt.js

### Base de données
- MySQL
- phpMyAdmin

### Outils de développement
- Visual Studio Code
- Postman
- XAMPP
- Git & GitHub

## 🗄️ 6. Modèle de données

La base de données `Event_Gestion` contient les principales tables suivantes :

| Table | Description |
|---|---|
| utilisateur | Informations des utilisateurs |
| administrateur | Comptes administrateurs |
| organisateur | Comptes organisateurs |
| participant | Comptes participants |
| evenement | Informations des événements |
| categorie | Catégories des événements |
| reservation | Réservations des participants |
| commentaire | Commentaires sur les événements |

## 🚀 7. Installation et lancement

### Prérequis
- Node.js et npm.
- Angular CLI.
- MySQL et XAMPP.
- Git.

### 1. Cloner le projet

```bash
git clone https://github.com/VOTRE-USERNAME/Intelli-Event.git
```

### 2. Configurer la base de données

- Démarrer MySQL depuis XAMPP.
- Ouvrir phpMyAdmin.
- Créer la base de données `Event_Gestion`.
- Importer le script SQL du projet.

### 3. Lancer le Backend

```bash
cd backend
npm install
```

Créer un fichier `.env` :

```env
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=Event_Gestion
DB_PORT=3306
JWT_SECRET=your_secret_key
```

Puis lancer le serveur :

```bash
node .
```

### 4. Lancer le Frontend

Dans un autre terminal :

```bash
cd evenement
npm install
npm start
```

Ouvrir l'application dans le navigateur :

```text
http://localhost:4200
```
---
## 📸 8. Captures d'écran

<details>
  <summary>Cliquez ici pour voir les interfaces de l'application</summary>
  
  ### Espace Utilisateur - Page d'Acceuil
  ![Home](./evenement/src/assets/pageAcceuil.png).
  ![Home](./evenement/src/assets/pageAcceuil1.png).

  ### Espace Administrateur - Page login
  ![Login](./evenement/src/assets/PagaConnection.png).

  ### Espace Utilisateur - Page d'inscription
  ![Inscription](./evenement/src/assets/PageInscription.png).

  ### Espace Administrateur - Gestion des Utilisateurs de platforme
  ![Listes des utilisateurs](./evenement/src/assets/ListesDesUtlAdmin.png).

  ### Espace Administrateur - Gestion des Evenements
  ![Listes des evenements](./evenement/src/assets/ListeDesEvenAdmin.png).

  ### Espace Administrateur - Gestion des Categories et des commentaires
  ![Listes des catalogues](./evenement/src/assets/ListCatComAdmin.png).

  ### Espace Organisateur - Listes des evenements
  ![Listes des Evenements](./evenement/src/assets/ListEventOrg.png).

  ### Espace Organisateur - Gestion des reservations
  ![Reservations](./evenement/src/assets/ReservationOrg.png).

  ### Espace Organisateur - Gestion des evenements
  ![Ajout event](./evenement/src/assets/Gs1.png).
  ![Modifier event](./evenement/src/assets/GSs2.png).

  ### Espace Participant - Détail Evènement et reservation
  ![Détail event(./evenement/src/assets/Reserv1.png).
  ![Reservation event](./evenement/src/assets/Reserv2.png).
</details>
---

## 🔮 9. Perspectives d'évolution

Intelli-Event est un projet évolutif. Plusieurs améliorations sont envisagées afin d'enrichir ses fonctionnalités et d'offrir une plateforme culturelle plus complète.

Les prochaines versions pourront intégrer un système de paiement sécurisé, des statistiques avancées, des notifications en temps réel et des fonctionnalités de personnalisation selon les préférences des participants.

## 👩‍💻 10. Auteur

**Projet académique : Intelli-Event**

Développé dans le cadre d'un projet universitaire.

**Domaine :** Développement Web

**Technologies principales :** Angular, Node.js, Express.js et MySQL.

---

⭐ *Intelli-Event – Découvrez, organisez et participez aux événements culturels !*
