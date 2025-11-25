# TP Spring Security avec JPA

## Objectifs pédagogiques
À la fin de ce TP, l’étudiant doit être capable de :  
- Décrire le flux complet d’authentification dans Spring Security  
- Configurer un formulaire de login personnalisé  
- Gérer les redirections après succès ou échec  
- Comprendre le rôle de chaque composant (`HttpSecurity`, `UserDetailsService`, `SecurityFilterChain`)  
- Implémenter une page de logout propre  

## Structure du projet
src
├─ main
│ ├─ java/ma/fstg/security
│ │ ├─ config/SecurityConfig.java
│ │ └─ web/AuthController.java
│ └─ resources/templates/
│ ├─ login.html
│ ├─ home.html
│ ├─ admin-dashboard.html
│ └─ user-dashboard.html


- `config/` : configuration Spring Security  
- `web/` : contrôleurs et logique métier  
- `templates/` : vues HTML (Thymeleaf)  

## Dépendances Maven
- `spring-boot-starter-web`  
- `spring-boot-starter-security`  
- `spring-boot-starter-thymeleaf`  
- `spring-boot-devtools`  

## Description du flux d’authentification
1. L’utilisateur accède à une ressource protégée, ex : `/user/dashboard`.  
2. Spring Security intercepte la requête via `SecurityFilterChain`.  
3. Si l’utilisateur n’est pas authentifié, il est redirigé vers `/login`.  
4. Le formulaire de login envoie un POST vers `/authenticate`.  
5. Spring Security vérifie les identifiants via `UserDetailsService`.  
6. En cas de succès → redirection vers `/home`.  
7. En cas d’échec → retour sur `/login?error=true`.  

## Utilisateurs pour les tests
| Nom d’utilisateur | Mot de passe | Rôle    | Accès                         |
|------------------|-------------|---------|-------------------------------|
| user             | 1111        | USER    | `/user/dashboard`             |
| admin            | 1234        | ADMIN   | Toutes les pages (`/admin/**`) |

## Commandes utiles MySQL
- Lister les tables : `SHOW TABLES;`  
- Vérifier la base de données : `SHOW DATABASES;`  

## Informations supplémentaires
- Pour afficher les logs détaillés de Spring Security :  
  Ajouter dans `application.properties` :  

- Pour gérer les mots de passe : utiliser `BCryptPasswordEncoder`  
- Les rôles doivent commencer par `ROLE_` pour être reconnus par Spring Security  

## Test 
-![1](https://github.com/user-attachments/assets/9a44a96a-59d1-40f6-b9ac-d2d7d8f9ec6f)
-![2](https://github.com/user-attachments/assets/792bc447-3e91-4b76-bdb9-5e6611324119)
-![3](https://github.com/user-attachments/assets/453d3918-a822-4485-b480-a20c17c93bf6)
-![4](https://github.com/user-attachments/assets/2d18789f-5c8d-4b20-b4af-eeae7d3122ee)
