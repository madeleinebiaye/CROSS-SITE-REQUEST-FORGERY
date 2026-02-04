PRÉSENTATION GÉNÉRALE
Ce dépôt présente un travail académique consacré aux attaques CSRF (Cross-Site Request Forgery), une vulnérabilité courante des applications web.
L’objectif du projet est de comprendre le fonctionnement de ce type d’attaque, d’en analyser les impacts, de réaliser des démonstrations pratiques dans un environnement contrôlé et de proposer des mesures de prévention efficaces.

Le projet s’inscrit dans un cadre pédagogique et vise à renforcer les compétences en sécurité des applications web.

ÉQUIPE PROJET
Travail présenté par :

Fatoumata Mahaman Sani

Madeleine Biaye

Mareme Dia

Sadiya Sadio Kane

Gali Moussa Dantia

Encadrement pédagogique :
Dr Ahmed Youssef KHLIL

OBJECTIFS DU PROJET

Comprendre le principe des attaques CSRF

Étudier le fonctionnement détaillé d’une attaque CSRF

Mettre en pratique des scénarios d’attaque dans un environnement sécurisé

Analyser les impacts techniques, financiers et organisationnels

Présenter les méthodes de prévention contre les attaques CSRF

OUTIL UTILISÉ
DVWA (Damn Vulnerable Web Application) est une application web volontairement vulnérable, utilisée à des fins d’apprentissage en cybersécurité.
Elle permet de tester différentes failles de sécurité web, notamment CSRF, XSS et SQL Injection, dans un environnement isolé et contrôlé.
DVWA fonctionne sur un serveur web avec PHP et une base de données MySQL et propose plusieurs niveaux de difficulté.

PRINCIPE D’UNE ATTAQUE CSRF
Une attaque CSRF consiste à forcer un utilisateur authentifié à exécuter une action non souhaitée sur une application web vulnérable.
L’attaque exploite la confiance accordée par le serveur aux requêtes provenant d’un navigateur déjà authentifié.

FONCTIONNEMENT D’UNE ATTAQUE CSRF
Une attaque CSRF se déroule généralement en plusieurs étapes :

Authentification de l’utilisateur
L’utilisateur se connecte à une application légitime et reçoit un cookie de session.

Préparation de la requête malveillante
L’attaquant conçoit une requête HTTP destinée à exécuter une action sensible (changement de mot de passe, transaction, modification de données).

Visite de la page piégée
L’utilisateur visite une page malveillante alors qu’il est encore authentifié sur le site légitime. Le cookie de session est automatiquement envoyé avec la requête.

Exécution de l’action à l’insu de l’utilisateur
Le serveur traite la requête comme légitime et exécute l’action demandée sans le consentement de l’utilisateur.

PARTIE PRATIQUE
La partie pratique a été réalisée à l’aide de DVWA avec différents niveaux de difficulté (faible, moyen et difficile).
Des scénarios ont été mis en œuvre afin de démontrer comment une attaque CSRF peut être exploitée et comment certaines protections peuvent être contournées lorsque des vulnérabilités supplémentaires sont présentes (comme XSS).

Cette approche permet de mieux comprendre l’évolution des mécanismes de défense selon le niveau de sécurité.

PRÉVENTION CONTRE LES ATTAQUES CSRF
Plusieurs mesures peuvent être mises en place pour se protéger contre les attaques CSRF :

Utilisation de jetons CSRF uniques pour chaque requête sensible

Vérification des en-têtes HTTP Origin et Referer

Configuration des cookies avec l’attribut SameSite

Utilisation des méthodes HTTP sécurisées (POST, PUT, DELETE)

Mise en place d’authentification renforcée (JWT, OAuth)

Double soumission de cookies

Ajout de CAPTCHA pour les actions critiques

Utilisation de requêtes AJAX avec en-têtes personnalisés

Une approche combinée de ces mécanismes permet de réduire considérablement les risques.

IMPACTS D’UNE ATTAQUE CSRF
Une attaque CSRF peut entraîner de lourdes conséquences, notamment :

Usurpation d’identité et actions malveillantes

Modification ou suppression de données sensibles

Fraudes financières

Propagation de malwares

Atteinte à la réputation de l’organisation

Sanctions légales et réglementaires

Compromission de comptes administrateurs

Effets en cascade sur d’autres systèmes interconnectés

CONCLUSION
Les attaques CSRF représentent une menace sérieuse pour la sécurité des applications web.
Elles exploitent la confiance accordée aux utilisateurs authentifiés et peuvent avoir des impacts critiques si aucune protection n’est mise en place.

La mise en œuvre de bonnes pratiques de sécurité, telles que l’utilisation de jetons CSRF, la sécurisation des cookies et la validation des requêtes, est essentielle pour protéger les utilisateurs et les systèmes d’information.

CONTENU DU DÉPÔT

README

Rapport du projet CSRF

Captures et fichiers de démonstration
