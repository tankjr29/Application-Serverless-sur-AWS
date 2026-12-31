<div align="center">

# 🌍 Site Web — Université Félix Houphouët-Boigny (UFHB)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](#) [![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](#) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](#) [![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20Lambda%20%7C%20API%20Gateway-232F3E?style=flat&logo=amazon-aws&logoColor=white)](#) [![GitHub Pages](https://img.shields.io/badge/D%C3%A9ploiement-GitHub%20Pages-222222?style=flat&logo=github)](#)

**[🇫🇷 Français](#-fran%C3%A7ais) • [🇬🇧 English](#-english)**

</div>

---

## 🇫🇷 Français

Maquette interactive de présentation de l’**Université Félix Houphouët-Boigny (UFHB)**, réalisée dans le cadre d’un **TP de Cloud Computing**. Le site met en avant les UFR, l’histoire, la vie étudiante et les défis de l’université à travers une interface moderne, responsive et adossée à une architecture **AWS serverless**.

### 🏛️ Objectifs du projet

* Créer une page d’accueil immersive avec image de fond et slogan
* Présenter les UFR sous forme de cartes interactives avec modales
* Intégrer une section historique et des statistiques clés
* Proposer un formulaire de contact avec envoi vers une API (upload d’image inclus)
* Afficher dynamiquement les soumissions reçues
* Gérer les erreurs de navigation via une page `404` personnalisée

### 🏗️ Architecture Cloud

```text
Utilisateur (Navigateur)
   │
   ├──► Amazon S3 (Hébergement statique : index.html, error.html, assets)
   │
   └──► Amazon API Gateway ──► AWS Lambda (Traitement des soumissions du formulaire)
```

### 📁 Structure du projet

```text
Site-Ufhb/
├── index.html          # Page principale du site
├── error.html          # Page d’erreur 404 personnalisée
├── image.png           # Image de fond du campus
└── README.md           # Documentation du projet
```

### 🚀 Technologies utilisées

| Couche | Technologies |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (responsive), JavaScript (DOM, fetch API) |
| **Backend Serverless** | AWS Lambda, Amazon API Gateway |
| **Hébergement** | Amazon S3 (Static Website Hosting) / GitHub Pages *(optionnel)* |

### 📌 Fonctionnalités clés

* Navigation fluide avec ancrages et défilement animé
* Cartes UFR interactives avec fenêtres modales détaillées
* Formulaire de contact avec prise en charge de l’upload d’image
* Affichage dynamique des soumissions reçues
* Design adaptatif (mobile, tablette et desktop)

### 🧪 Tester en local

1. Cloner le dépôt :

   ```bash
   git clone git@github.com:JunRoot29/Site-Ufhb.git
   cd Site-Ufhb
   ```
2. Ouvrir `index.html` dans un navigateur web.
3. Tester la navigation, les modales UFR et le formulaire de contact.

### 🛠️ Déploiement sur GitHub Pages *(optionnel)*

1. Aller dans **Settings → Pages** du dépôt GitHub.
2. Sélectionner la branche `main` (ou `master`) puis enregistrer.
3. Le site sera accessible à l’adresse :\
   `https://junroot29.github.io/Site-Ufhb/`

### ⚠️ Avertissement

> Ce site est une **maquette fictive** réalisée à des fins pédagogiques dans le cadre d’un TP de cloud computing. Il ne représente pas le site officiel de l’UFHB.

---

## 🇬🇧 English

Interactive mockup showcasing **Félix Houphouët-Boigny University (UFHB)**, created as part of a **Cloud Computing assignment**. It highlights the university’s faculties (UFR), history, student life, and current challenges through a modern, responsive interface powered by a **serverless AWS** backend.

### 🏛️ Project Goals

* Create an immersive homepage with background imagery and slogan
* Showcase UFRs using interactive cards with modal details
* Include a historical section and key statistics
* Provide a contact form connected to an API (with image upload support)
* Dynamically display received submissions
* Handle broken routes with a custom `404` error page

### 🏗️ Cloud Architecture

```text
User (Browser)
   │
   ├──► Amazon S3 (Static Hosting: index.html, error.html, assets)
   │
   └──► Amazon API Gateway ──► AWS Lambda (Form submission handler)
```

### 📁 Project Structure

```text
Site-Ufhb/
├── index.html          # Main website page
├── error.html          # Custom 404 error page
├── image.png           # Campus background image
└── README.md           # Project documentation
```

### 🚀 Technologies Used

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (responsive), JavaScript (DOM, fetch API) |
| **Serverless Backend** | AWS Lambda, Amazon API Gateway |
| **Hosting** | Amazon S3 (Static Website Hosting) / GitHub Pages *(optional)* |

### 📌 Key Features

* Smooth navigation with anchor links and animated scrolling
* Interactive UFR cards with detailed modal views
* Contact form with image upload support
* Real-time / dynamic display of received submissions
* Responsive design for mobile, tablet, and desktop

### 🧪 Run Locally

1. Clone the repository:

   ```bash
   git clone git@github.com:JunRoot29/Site-Ufhb.git
   cd Site-Ufhb
   ```
2. Open `index.html` in your web browser.
3. Explore the interactions, modals, and contact form.

### 🛠️ Deploy with GitHub Pages *(optional)*

1. Go to the repository **Settings → Pages**.
2. Enable **GitHub Pages** on the `main` (or `master`) branch.
3. The site will be live at:\
   `https://junroot29.github.io/Site-Ufhb/`

### ⚠️ Disclaimer

> This website is a **fictional mockup** created for educational purposes as part of a cloud computing lab. It does not represent the official UFHB website.

---

## 📬 Contact

**Junior Agbenonzan**\
📧 [junioragbenonzan31@gmail.com](mailto:junioragbenonzan31@gmail.com)

<div align="center"> Fait avec ❤️ et ☕ à Abidjan | © 2025 Junior Kossivi </div>
