# ATELIER : Consommer une API REST avec Retrofit

## Objectifs

* Configurer Retrofit dans un projet Flutter
* Appeler une API REST pour récupérer une liste d’objets
* Récupérer un objet par ID
* Afficher la liste et le détail dans l’interface Flutter

---

## 1. Architecture du Projet

```
lib/
 ├── data/
 │   ├── models/
 │   │   └── post.dart
 │   └── network/
 │       └── rest_client.dart
 ├
 │── contacts_page.dart
 │── contact_form_page.dart
 │── contact_details_page.dart
 │── posts_page.dart
 └── main.dart
```

### Explication

* **data/models** : contient les classes de données (Post).
* **data/network** : contient la configuration Retrofit pour les appels API.
* **main.dart** : point d’entrée de l’application Flutter.

---

## 2. Dépendances (pubspec.yaml)

```
dependencies:
  dio: ^5.7.0
  retrofit: ^4.9.0
  logger: ^2.6.0
  json_annotation: ^4.9.0

dev_dependencies:
  retrofit_generator: ^10.0.1
  build_runner: ^2.6.0
  json_serializable: ^6.10.0
```

Exécutez :

```
flutter pub get
```

---

## 3. Génération du code

Utilisez la commande suivante pour générer les fichiers automatiques `*.g.dart` :

```
flutter pub run build_runner build --delete-conflicting-outputs
```

---

## 4. Captures d'écran du projet

### a) Modèle Post (post.dart)

<img width="1919" height="970" alt="Screenshot 2025-11-11 091922" src="https://github.com/user-attachments/assets/5ace7fb5-a025-4c1e-bdf6-1904a97c3979" />

### b) Code généré automatiquement (post.g.dart)

<img width="1919" height="970" alt="Screenshot 2025-11-11 091937" src="https://github.com/user-attachments/assets/44ee43e9-255d-4eae-a406-7e3ebb497165" />

### c) Interface Retrofit et affichage de la liste (posts_page.dart)

<img width="1919" height="963" alt="Screenshot 2025-11-11 091959" src="https://github.com/user-attachments/assets/78b1fa4a-4248-4e53-a846-983674b0f6ac" />

### d) Code généré pour Retrofit (posts_page.g.dart)

<img width="1917" height="972" alt="Screenshot 2025-11-11 092014" src="https://github.com/user-attachments/assets/3c384f77-5df1-44c1-81f4-08307320f457" />

---

## 5. Description Fonctionnelle

L’application affiche une liste de publications provenant de l’API publique JSONPlaceholder.
Chaque publication contient un titre et une description.

L’utilisateur peut :

* Actualiser la liste avec un balayage vers le bas (RefreshIndicator).
* Cliquer sur un post pour afficher le détail complet dans une fenêtre de dialogue.

---

## 6. Résultats

* Les données sont correctement récupérées depuis l’API.
* Le design est simple, clair et adapté au mobile.
* Le code Retrofit et la sérialisation JSON sont fonctionnels et gérés automatiquement.

---

## 7. Conclusion

Ce TP a permis de comprendre le fonctionnement de Retrofit, l’intégration d’API REST dans Flutter, ainsi que la structuration d’un projet avec des couches séparées (data, network, ui).
Le projet est prêt à être enrichi pour gérer d’autres endpoints ou opérations CRUD.

---

## 8. Informations

Réalisé par : **Ayoub Faradi**
Encadré par : **Mr.Abdelmajid BOUSSELHAM**
Université Mundiapolis – Licence Développement Logiciel
Date : Novembre 2025
