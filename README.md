Atelier : Consommer plusieurs API REST avec Retrofit (Flutter)
Objectif du projet

Ce projet Flutter illustre comment :

Consommer plusieurs API REST (GitHub, OpenWeather, JSONPlaceholder…)

Utiliser Retrofit + Dio pour gérer les requêtes HTTP

Sérialiser automatiquement les données grâce à json_serializable

Afficher les informations dans des interfaces modernes et séparées (GitHub Users, Météo, Posts…)

Organiser le code avec une architecture claire et modulaire

L’application est composée de 3 grands modules fonctionnels :

Gestion des utilisateurs GitHub

Affichage de la météo

Affichage des posts JSONPlaceholder

Structure du Projet

lib/
 ├── data/
 │   ├── models/
 │   │   ├── meteo_info.dart
 │   │   ├── post.dart
 │   │   ├── post.g.dart
 │   │   ├── repo.dart
 │   │   ├── repo.g.dart
 │   │   ├── user.dart
 │   │   └── user.g.dart
 │   └── network/
 │       ├── github_client.dart
 │       ├── github_client.g.dart
 │       ├── meteo_client.dart
 │       ├── meteo_client.g.dart
 │       ├── rest_client.dart
 │       └── rest_client.g.dart
 ├── ui/
 │   ├── contact_details_page.dart
 │   ├── contact_form_page.dart
 │   ├── contacts_page.dart
 │   ├── github_page.dart
 │   ├── meteo_page.dart
 │   ├── posts_page.dart
 │   └── users_page.dart
 └── main.dart

Dépendances nécessaires (pubspec.yaml)
dependencies:
  dio: ^5.7.0
  retrofit: ^4.9.0
  logger: ^2.6.0
  json_annotation: ^4.9.0

dev_dependencies:
  retrofit_generator: ^10.0.1
  build_runner: ^2.6.0
  json_serializable: ^6.10.0

Installation
flutter pub get
flutter pub run build_runner build --delete-conflicting-outputs

PARTIE 1 — MODELS

Tous les fichiers modèles présents dans lib/data/models.

 meteo_info.dart
<img width="1452" height="881" alt="image" src="https://github.com/user-attachments/assets/588ef59f-66b6-42e9-8a5e-d95d5a3ffde8" />


post.dart
<img width="1387" height="588" alt="image" src="https://github.com/user-attachments/assets/db9bd8ec-77be-4e0b-ac89-23668bda1ce7" />

post.g.dart
<img width="1392" height="665" alt="image" src="https://github.com/user-attachments/assets/ad23726a-bb80-428a-9306-aaa07f929065" />

repo.dart
<img width="1438" height="921" alt="image" src="https://github.com/user-attachments/assets/8e41c8e8-f6c2-4464-b013-2587e35c4de3" />

repo.g.dart
<img width="1414" height="883" alt="image" src="https://github.com/user-attachments/assets/f5cda0cf-9c33-483d-8d78-bbdc4653e452" />

user.dart
<img width="1376" height="774" alt="image" src="https://github.com/user-attachments/assets/41ec6946-74bf-48cc-8ebe-23335098d034" />

user.g.dart
<img width="1426" height="627" alt="image" src="https://github.com/user-attachments/assets/f22b6e35-5abf-410e-b4ac-32ebe7abed74" />

PARTIE 2 — NETWORK (API Clients)
github_client.dart
<img width="1424" height="480" alt="image" src="https://github.com/user-attachments/assets/b25673a4-de36-48e0-ba5d-b36b4c25740f" />


github_client.g.dart
<img width="1455" height="907" alt="image" src="https://github.com/user-attachments/assets/2b9a2893-17c5-431d-a3bc-0c44603d58da" />

meteo_client.dart
<img width="1239" height="629" alt="image" src="https://github.com/user-attachments/assets/831bcdcf-98ff-411e-9d50-1b5a7e99367b" />

meteo_client.g.dart
<img width="1451" height="922" alt="image" src="https://github.com/user-attachments/assets/02c5b7fb-2855-4aac-b4a2-cfe4d33c6a8c" />

rest_client.dart
<img width="1424" height="581" alt="image" src="https://github.com/user-attachments/assets/d271a4f9-c57a-4270-8237-5e862cf7cf99" />

rest_client.g.dart
<img width="1456" height="933" alt="image" src="https://github.com/user-attachments/assets/aceb205e-5844-4457-a7be-4effa48bcce1" />

PARTIE 3 — INTERFACE UTILISATEUR (UI)

Les pages Flutter dans lib/ui.

github_page.dart
<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/71e0ded0-deb5-47e3-8c1a-ed8d1271ba10" />

users_page.dart
<img width="1903" height="973" alt="image" src="https://github.com/user-attachments/assets/201b93ac-5845-4df5-8367-ad0cd7e29eb8" />

meteo_page.dart
<img width="1919" height="1025" alt="image" src="https://github.com/user-attachments/assets/c2b42d21-7934-4bbb-8ad5-31af0ee76142" />

posts_page.dart
<img width="1917" height="971" alt="image" src="https://github.com/user-attachments/assets/ac4578b2-9e18-49e8-a439-a0501e50a111" />


contacts_page.dart
<img width="1919" height="1012" alt="image" src="https://github.com/user-attachments/assets/33ee4c2d-650a-4377-9724-e823bd9a751e" />

contact_form_page.dart
<img width="1914" height="1018" alt="image" src="https://github.com/user-attachments/assets/f6b349f5-9da0-45e9-8493-b229fb480cf4" />

contact_details_page.dart
<img width="1919" height="1006" alt="image" src="https://github.com/user-attachments/assets/6313bc29-9efe-4e1a-9868-16b5759d1c24" />


Résultats Fonctionnels
L’application permet :

- Consommer plusieurs API REST
- Sérialiser les données JSON automatiquement
- Séparer clairement les couches data / network / ui
- Naviguer entre plusieurs pages
- Afficher des données dynamiques (GitHub, météo, posts)
- Gérer les erreurs API
- Utiliser Retrofit dans un projet réel

Conclusion

Ce projet m’a permis de :

Maîtriser l’utilisation de Retrofit + Dio dans Flutter

Consommer des API REST variées

Structurer un projet de manière propre et modulaire

Créer plusieurs interfaces fonctionnelles (listes, détails, recherche…)

Gérer la génération automatique de code avec build_runner

Cette base peut être étendue pour intégrer :
- Authentification
- CRUD complet
- Recherche avancée
- Gestion du cache

--- 

Réalisé par : Ayoub Faradi

Encadré par : Mr. Abdelmajid BOUSSELHAM

Université : Mundiapolis

Formation : Licence Développement Logiciel

Date : Novembre 2025
