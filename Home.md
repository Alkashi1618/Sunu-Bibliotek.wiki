Welcome to the Sunu-Bibliotek wiki!

# 📚 SUNU BIBLIOTEK - GUIDE COMPLET FINAL

## 🎯 PROJET TERMINÉ - MODULES IMPLÉMENTÉS

### ✅ **MODULE 1 : GESTION DES UTILISATEURS**
- Entités : `Utilisateur`, `TypeUtilisateur`, `Role`
- DAO, Service, Servlet
- 4 pages JSP (liste, ajout, modification, détails)

### ✅ **MODULE 2 : GESTION DES EMPRUNTS**
- Entités : `Emprunt`, `StatutEmprunt`
- DAO, Service, Servlet
- 4 pages JSP (liste, création, retards, historique)
- Calcul automatique des pénalités (100 FCFA/jour)
- Limites d'emprunts par type d'utilisateur

### ✅ **MODULE 3 : DISPONIBILITÉ DES DOCUMENTS**
- `Document` mis à jour avec : quantité, ISBN, emplacement
- Méthodes : `estDisponible()`, `emprunter()`, `retourner()`

### ✅ **MODULE 4 : RÉSERVATIONS**
- Entités : `Reservation`, `StatutReservation`
- DAO, Service, Servlet
- 2 pages JSP (liste, création)
- Durée de validité : 7 jours

### ✅ **MODULE 5 : AUTHENTIFICATION & SÉCURITÉ**
- `LoginServlet`, `LogoutServlet`
- `AuthenticationFilter`, `AuthorizationFilter`
- Page login avec comptes de démo
- Gestion des sessions (30 min)

### ✅ **MODULE 6 : STATISTIQUES AVANCÉES**
- `StatistiqueService` avec analyses complètes
- Top documents/utilisateurs
- Stats par type, par mois
- Taux de retour à temps
- Page JSP avec graphiques

### ✅ **MODULE 11 : CATÉGORIES**
- Entité `Categorie`
- DAO, Service, Servlet
- 2 pages JSP (liste en grille, ajout)
- Relation ManyToOne avec Document

### ✅ **INTERFACE UTILISATEUR FINALE**
- Menu de navigation global (`menu.jsp`)
- Messages flash (success, error, warning, info)
- Page d'accueil animée
- Dashboard amélioré
- Design moderne et responsive

---

## 📦 **STRUCTURE COMPLÈTE DU PROJET**

```
cyberboys-bibliotheque/
├── src/main/java/
│   └── sn/ucad/m1/sunubibliotek/Cyberboys/
│       ├── entities/
│       │   ├── Document.java (mis à jour)
│       │   ├── Livre.java
│       │   ├── Revue.java
│       │   ├── Dictionnaire.java
│       │   ├── Utilisateur.java
│       │   ├── TypeUtilisateur.java (enum)
│       │   ├── Role.java (enum)
│       │   ├── Emprunt.java
│       │   ├── StatutEmprunt.java (enum)
│       │   ├── Reservation.java
│       │   ├── StatutReservation.java (enum)
│       │   └── Categorie.java
│       ├── dao/
│       │   ├── DocumentDAO.java (mis à jour)
│       │   ├── UtilisateurDAO.java
│       │   ├── EmpruntDAO.java
│       │   ├── ReservationDAO.java
│       │   └── CategorieDAO.java
│       ├── services/
│       │   ├── BibliothequeService.java
│       │   ├── UtilisateurService.java
│       │   ├── EmpruntService.java
│       │   ├── ReservationService.java
│       │   ├── CategorieService.java
│       │   └── StatistiqueService.java
│       ├── controllers/
│       │   ├── DocumentServlet.java
│       │   ├── UtilisateurServlet.java
│       │   ├── EmpruntServlet.java
│       │   ├── ReservationServlet.java
│       │   ├── CategorieServlet.java
│       │   ├── StatistiqueServlet.java
│       │   ├── LoginServlet.java
│       │   ├── LogoutServlet.java
│       │   └── DashboardServlet.java
│       ├── filters/
│       │   ├── AuthenticationFilter.java
│       │   └── AuthorizationFilter.java
│       └── utils/
│           ├── JPAUtil.java
│           └── AppContextListener.java
├── src/main/resources/
│   └── META-INF/
│       └── persistence.xml (mis à jour)
├── src/main/webapp/
│   ├── index.jsp (nouvelle version animée)
│   └── WEB-INF/
│       ├── web.xml
│       └── pages/
│           ├── menu.jsp (NOUVEAU - fragment réutilisable)
│           ├── login.jsp
│           ├── dashboard.jsp (mis à jour avec menu)
│           ├── liste-documents.jsp
│           ├── ajouter-document.jsp
│           ├── modifier-document.jsp
│           ├── liste-utilisateurs.jsp
│           ├── ajouter-utilisateur.jsp
│           ├── modifier-utilisateur.jsp
│           ├── details-utilisateur.jsp
│           ├── liste-emprunts.jsp
│           ├── creer-emprunt.jsp
│           ├── emprunts-en-retard.jsp
│           ├── historique-emprunts.jsp
│           ├── liste-reservations.jsp
│           ├── creer-reservation.jsp
│           ├── liste-categories.jsp
│           ├── ajouter-categorie.jsp
│           ├── statistiques.jsp
│           └── error.jsp
└── pom.xml
```

---

## 🚀 **INSTALLATION ET DÉPLOIEMENT**

### **1. Prérequis**
- JDK 11+
- MySQL 8.0+
- Apache Tomcat 9.x
- Maven 3.6+
- Eclipse IDE

### **2. Configuration Base de Données**

```sql
CREATE DATABASE bibliotheque_ucad CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Puis exécutez le script `donnees-test.sql` (artifact #30)

### **3. Configuration persistence.xml**

Vérifiez les paramètres de connexion dans `src/main/resources/META-INF/persistence.xml` :
```xml
<property name="javax.persistence.jdbc.url" value="jdbc:mysql://localhost:3306/bibliotheque_ucad..."/>
<property name="javax.persistence.jdbc.user" value="root"/>
<property name="javax.persistence.jdbc.password" value=""/>
```

### **4. Compilation et Déploiement**

```bash
# Nettoyer et compiler
mvn clean install

# Déployer sur Tomcat
# Copier target/sunubibliotek-cyberboys.war dans $TOMCAT_HOME/webapps/
# OU utiliser Eclipse : Run As → Run on Server
```

### **5. Accès à l'Application**

**URL** : `http://localhost:8080/sunubibliotek-cyberboys/`

**Comptes de test** :

| Email | Mot de passe | Rôle |
|-------|--------------|------|
| admin@bibliotek.sn | admin123 | Administrateur |
| biblio@bibliotek.sn | biblio123 | Bibliothécaire |
| lecteur@bibliotek.sn | lecteur123 | Lecteur |

---

## 🎨 **FONCTIONNALITÉS PRINCIPALES**

### **Pour les Administrateurs/Bibliothécaires :**
- ✅ Gestion complète des documents (CRUD)
- ✅ Gestion des utilisateurs
- ✅ Gestion des emprunts et retours
- ✅ Gestion des réservations
- ✅ Gestion des catégories
- ✅ Statistiques avancées
- ✅ Alertes emprunts en retard
- ✅ Calcul automatique des pénalités

### **Pour les Lecteurs :**
- ✅ Consultation des documents
- ✅ Voir ses emprunts en cours
- ✅ Réserver des documents non disponibles
- ✅ Historique personnel

---

## 📊 **STATISTIQUES DISPONIBLES**

- Total documents, utilisateurs, emprunts
- Documents les plus empruntés (Top 5)
- Utilisateurs les plus actifs (Top 5)
- Répartition par type de document
- Répartition par type d'utilisateur
- Emprunts par mois (6 derniers mois)
- Taux de retour à temps
- Pénalités totales

---

## 🔒 **SÉCURITÉ**

- **Authentification** : Obligatoire pour toutes les pages (sauf login et accueil)
- **Autorisation** : Filtrage par rôle (Admin, Bibliothécaire, Lecteur)
- **Sessions** : Durée 30 minutes, gestion automatique
- **Mots de passe** : Hashés (simple hash, à améliorer avec BCrypt en production)

---

## 📱 **DESIGN & UX**

- **Responsive** : Compatible mobile, tablette, desktop
- **Animations** : Transitions fluides, effets hover
- **Messages flash** : Feedback visuel pour toutes les actions
- **Navigation** : Menu global sur toutes les pages authentifiées
- **Couleurs** : Gradient violet/bleu (brand identity)
- **Icônes** : Emojis pour une interface friendly

---

## ⚙️ **RÈGLES MÉTIER**

### **Emprunts**
- Durée standard : **14 jours**
- Pénalité de retard : **100 FCFA/jour**
- Limites par type :
  - Étudiants : 3 emprunts max
  - Enseignants : 10 emprunts max
  - Personnel : 5 emprunts max
  - Externes : 2 emprunts max
- Impossible d'emprunter si retard en cours

### **Réservations**
- Durée de validité : **7 jours**
- Uniquement pour documents non disponibles
- Notification quand document disponible

### **Documents**
- Gestion automatique des quantités disponibles
- Catégorisation optionnelle
- ISBN, emplacement, date d'ajout

---

## 🐛 **DÉPANNAGE**

### **Problème : Page blanche après login**
**Solution** : Exécuter le script `donnees-test.sql` pour créer des données

### **Problème : Erreur JPA**
**Solution** : Vérifier que toutes les entités sont dans `persistence.xml`

### **Problème : Caractères accentués mal affichés**
**Solution** : Vérifier l'encodage UTF-8 dans `persistence.xml` et `web.xml`

---

## 📈 **AMÉLIORATIONS FUTURES (Optionnelles)**

- [ ] Module Historique/Audit (traçabilité complète)
- [ ] Export PDF/Excel des rapports
- [ ] Notifications par email
- [ ] Code-barres/QR codes pour documents
- [ ] API REST pour mobile
- [ ] Dashboard en temps réel (WebSockets)
- [ ] Support multilingue (i18n)
- [ ] BCrypt pour les mots de passe
- [ ] Pagination des listes
- [ ] Filtres avancés

---

## 👨‍💻 **CRÉDITS**

**Développé par** : Cyberboys Team  
**Établissement** : UCAD - Université Cheikh Anta Diop de Dakar  
**Formation** : Master 1 Informatique  
**Année** : 2025  

**Technologies** :
- Java 11
- JPA/Hibernate 5.6
- MySQL 8.0
- Servlets/JSP
- Maven
- Apache Tomcat 9

---

## 📄 **LICENCE**

Projet académique - UCAD 2025

**Fait avec ❤️ à Dakar, Sénégal 🇸🇳**
