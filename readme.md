Room Reservation Management System
Description

Ce projet est une application Java développée avec JPA et Hibernate permettant la gestion des réservations de salles.
Il permet de gérer les utilisateurs, les salles, les équipements et les réservations à l’aide d’une base de données H2 en mémoire.

L’objectif principal du projet est de mettre en pratique :

La persistance avec JPA

L’implémentation Hibernate

Les relations entre entités

Les validations avec Hibernate Validator

La configuration d’un projet Maven

Technologies utilisées

Java 11 ou 17

Maven

JPA 2.2

Hibernate ORM 5.6

Hibernate Validator

H2 Database (base de données en mémoire)

SLF4J pour les logs

Structure du projet
room-reservation/
(voir la capture dans le fichier docs)
Modèle de données

Le système repose sur quatre entités principales :

1. User

Représente un utilisateur qui peut effectuer des réservations.

Champs principaux :

id

nom

prenom

email

Relation :

OneToMany avec Reservation

2. Room

Représente une salle qui peut être réservée.

Champs principaux :

id

nom

capacite

description

Relations :

OneToMany avec Reservation

ManyToMany avec Equipement

3. Equipement

Représente un équipement disponible dans une salle.

Champs principaux :

id

nom

Relation :

ManyToMany avec Room

4. Reservation

Représente une réservation effectuée par un utilisateur pour une salle.

Champs principaux :

id

dateDebut

dateFin

motif

Relations :

ManyToOne avec User

ManyToOne avec Room

Relations entre entités

Un User peut avoir plusieurs Reservations.

Une Room peut avoir plusieurs Reservations.

Une Room peut contenir plusieurs Equipements.

Un Equipement peut appartenir à plusieurs Rooms.

Configuration de la base de données

La base de données utilisée est H2 en mémoire.

Configuration principale dans persistence.xml :

URL : jdbc:h2:mem:testdb

Dialect : H2Dialect

hbm2ddl.auto = update

show_sql = true

La base est recréée à chaque démarrage.

Validation

Le projet utilise Hibernate Validator pour :

Vérifier que les champs obligatoires ne sont pas vides

Vérifier le format des emails

Vérifier les tailles maximales des champs texte

Vérifier les valeurs numériques minimales

Installation et exécution
1. Cloner le projet
   git clone <repository_url>
2. Ouvrir avec IntelliJ IDEA

Ouvrir le dossier comme projet Maven.

3. Télécharger les dépendances

Dans IntelliJ :

Clic droit sur pom.xml

Maven

Reload Project

4. Exécuter l’application

Lancer la classe principale contenant la méthode main.

Objectifs pédagogiques

Ce projet permet de comprendre :

Le fonctionnement des entités JPA

Les annotations principales (@Entity, @Id, @OneToMany, @ManyToMany, etc.)

Les relations bidirectionnelles

La gestion des clés étrangères

La configuration d’Hibernate

La validation des données

Améliorations possibles

Ajouter une interface graphique

Ajouter une API REST avec Spring Boot

Ajouter des tests unitaires complets

Implémenter la gestion des conflits de réservation

Ajouter la pagination et des requêtes personnalisées

Auteur

Nom : Abderrahmame SOUAIKI
Projet académique réalisé dans le cadre d’un TP JPA/hibernate