# Rapport de l'Atelier : Application Distribuée JEE
Mise en place d'une application distribuée EJB, JPA et Servlet/JSP

Université Abdelmalek Essaadi
Faculté des Sciences et Techniques de Tanger (FSTT)

Département : Génie Informatique

Filière : Cycle Ingénieur - Logiciels et Systèmes Intelligents (LSI)

Module : Applications distribuées

Encadré par : Pr. ELAACHAK LOTFI

Réalisé par : JUNAID UTHMAN

Application web 3‑tiers basée sur Jakarta EE (EJB, JPA, Servlets/JSP) pour gérer CRUD des étudiants, modules et notes.

# Objectif de l'atelier

Créer une application distribuée 3‑tiers :

Couche métier : EJB

Persistance : JPA/Hibernate

Présentation : Servlets/JSP

Technologies utilisées

Serveur d'application : WildFly 37

Base de données : MySQL

IDE : IntelliJ IDEA Ultimate

Build : Maven

Couche métier : EJB 3 (Stateless Session Beans)

Persistance : Jakarta Persistence (JPA) / Hibernate

Présentation : Servlets & JSP avec JSTL

# Architecture du projet

Structure Maven multi-modules :

master : POM parent

projet-ejb : Backend (EJB, entités JPA, persistence.xml)

projet-web : Frontend (Servlets, JSP) dépendant du module EJB

Le module web utilise les EJB via @Remote / @EJB.

# Prérequis de configuration
Base de données MySQL

Créer la base et les tables :

CREATE DATABASE IF NOT EXISTS Getudiants;
USE Getudiants;

CREATE TABLE IF NOT EXISTS etudiant (
    id_etudiant INT AUTO_INCREMENT PRIMARY KEY,
    nom VARCHAR(100),
    prenom VARCHAR(100),
    cne VARCHAR(50) UNIQUE,
    adresse VARCHAR(255),
    niveau VARCHAR(50)
);

CREATE TABLE IF NOT EXISTS modules (
    id_module INT AUTO_INCREMENT PRIMARY KEY,
    nom_module VARCHAR(100) NOT NULL,
    semestre VARCHAR(50)
);

CREATE TABLE IF NOT EXISTS suivie (
    id_suivie INT AUTO_INCREMENT PRIMARY KEY,
    id_etudiant INT,
    id_module INT,
    note DOUBLE,
    date_notation DATE,
    FOREIGN KEY (id_etudiant) REFERENCES etudiant(id_etudiant),
    FOREIGN KEY (id_module) REFERENCES modules(id_module)
);

Serveur d'application WildFly

Ajouter le driver MySQL (Connector/J) comme module WildFly

Configurer une DataSource JTA (java:jboss/datasources/Getudiants) dans standalone.xml

Exemple minimal :

<datasource jndi-name="java:jboss/datasources/Getudiants" pool-name="Getudiants">
    <connection-url>jdbc:mysql://localhost:3306/Getudiants</connection-url>
    <driver>mysql</driver>
    <security>
        <user-name>root</user-name>
        <password>&lt;DB_PASSWORD&gt;</password>
    </security>
</datasource>

Configuration du projet

projet-ejb/pom.xml : packaging ejb

projet-web/pom.xml : packaging war, dépendance vers projet-ejb

<dependency>
    <groupId>com.fstt.demo</groupId>
    <artifactId>projet-ejb</artifactId>
    <version>${project.version}</version>
    <type>ejb</type>
</dependency>


persistence.xml (dans projet-ejb/src/main/resources/META-INF) référence la DataSource JTA.

Exemple minimal :

<persistence-unit name="cnx" transaction-type="JTA">
    <jta-data-source>java:jboss/datasources/Getudiants</jta-data-source>
    <properties>
        <property name="hibernate.dialect" value="org.hibernate.dialect.MySQLDialect" />
        <property name="hibernate.hbm2ddl.auto" value="create" />
    </properties>
</persistence-unit>

# Déploiement et exécution
Via IntelliJ + WildFly

Ajouter WildFly local dans Run/Debug Configurations...

Déployer projet-web:war exploded

Démarrer le serveur depuis IntelliJ

Exemples d'URLs :

http://localhost:8080/projet-web/etudiants

http://localhost:8080/projet-web/modules

http://localhost:8080/projet-web/suivies

Via Maven
mvn clean package
Déployer le WAR généré dans target/ sur WildFly

# Structure du projet
master/
├─ projet-ejb/
│  └─ src/main/java/com/fstt/demo/ejb
├─ projet-web/
│  └─ src/main/webapp
└─ docs/

# Résultats

Interface fonctionnelle pour gérer les étudiants, modules et notes (CRUD). L’application est prête à être utilisée et testée.