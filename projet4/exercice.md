StarSail Inc.
Amélioration des pratiques DevOps
Rapport d’audit 

Introduction

Je suis responsable des processus DevOps chez StarSail Inc., une entreprise dont la mission est de créer de nouveaux services de géolocalisation grâce à l’intelligence artificielle. Actuellement nous travaillons sur le projet StarMap, une application d’astrolabe numérique, permettant de positionner son utilisateur via une IA capable d’analyser la position des étoiles.
Cet audit vise à conduire une stratégie de modernisation des pratiques de développement et de suivi de la production.

État des lieux

Cycle de développement

![Schéma du cycle de développement](Developpement.drawio.png "Schéma du cycle de développement")

Les développeurs utilisent une méthodologie agile pour itérer sur les demandes du client.
Cycle de déploiement

![Schéma du cycle de déploiement](cycle de déploiement.drawio.png "Schéma du cycle de déploiement")

Les adminsys discutent par email avec les developeurs et le client pour organiser le déploiement du code sur les serveurs idoines.
Inventaire des technologies

Équipe	Technologie	Catégorie	Description	URL
dev Postgresql Database PostgreSQL is a free and open-source relational database management system (RDBMS) emphasizing extensibility and SQL compliance. https://postgresql.org/

dev	Docker Compose	Deployment Platform	Docker Compose is a tool for defining and running multi-container applications. It is the key to unlocking a streamlined and efficient development and deployment experience.	https://docs.docker.com/compose/

Ops	ansible	Deployment Platform	Ansible is a suite of software tools that enables infrastructure as code. It is open-source and the suite includes software provisioning, configuration management, and application deployment functionality.	https://www.ansible.com/

Ops	docker	Deployment Platform	Docker is a set of platform as a service (PaaS) products that use OS-level virtualization to deliver software in packages called containers.	https://www.docker.com/

dev	Go	Langage	Go, également connu sous le nom de Golang, est un langage de programmation open source développé par Google. Il est conçu pour être simple, fiable et efficace, avec une syntaxe claire et une gestion avancée de la concurrence. 	https://go.dev/

dev	 PHP	Langage	PHP, est un langage de programmation libre,  principalement utilisé pour produire des pages Web dynamiques via un serveur web, mais pouvant également fonctionner comme n'importe quel langage interprété de façon locale.	https://www.php.net/

dev	 TypeScript	Langage	TypeScript est un langage de programmation libre développé par Microsoft qui a pour but d'améliorer et de sécuriser la production de code JavaScript. Il s'agit d'un sur-ensemble syntaxique strict de JavaScript (c'est-à-dire que tout code JavaScript correct peut être utilisé avec TypeScript). Le code TypeScript est transcompilé en JavaScript et peut ainsi être interprété par n'importe quel navigateur web ou moteur JavaScript.	https://www.typescriptlang.org

Ops	bash	Langage	Bash is an interactive command interpreter and programming language developed for Unix-like operating systems.	http://www.gnu.org/software/bash/

dev	 Symfony	Language Framework	Symfony est un ensemble de composants PHP ainsi qu'un framework MVC libre écrit en PHP. Il fournit des fonctionnalités modulables et adaptables qui permettent de faciliter et d’accélérer le développement d'un site web.	https://www.symfony.com

dev	 Stimulus	Language Framework	Stimulus is a JavaScript framework with modest ambitions. It doesn’t seek to take over your entire front-end—in fact, it’s not concerned with rendering HTML at all. Instead, it’s designed to augment your HTML with just enough behavior to make it shine. Stimulus pairs beautifully with Turbo to provide a complete solution for fast, compelling applications with a minimal amount of effort.	https://stimulus.hotwired.dev/

dev	Composer	Language Framework	Composer est un logiciel gestionnaire de dépendances libre écrit en PHP. Il permet à ses utilisateurs de déclarer et d'installer les bibliothèques dont le projet principal a besoin.	https://getcomposer.org/

dev	NPM	Language Framework	npm est le gestionnaire de paquets par défaut pour l'environnement d'exécution JavaScript Node.js.	https://www.npmjs.com

Ops	Debian	OS	Debian est un projet communautaire qui vise à développer et à maintenir un système d'exploitation basé sur le noyau Linux. Ce système d'exploitation, est réputé pour sa stabilité, sa sécurité et sa richesse fonctionnelle. Il est composé de logiciels libres et open source, et est développé et entretenu par des milliers de bénévoles du monde entier.	https://www.debian.org/

Ops	apt	OS	Advanced Package Tool (APT) is a free-software user interface that works with core libraries to handle the installation and removal of software on Debian and Debian-based Linux distributions.	https://wiki.debian.org/AptCLI

Ops	trivy	Security	Use Trivy to find vulnerabilities (CVE) & misconfigurations (IaC) across code repositories, binary artifacts, container images, Kubernetes clusters, and more. All in one tool!	https://trivy.dev/latest/

dev	PHPUnit	Test	PHPUnit est un framework open source de tests unitaires dédié au langage de programmation PHP	https://phpunit.de/

dev	Jest	Test	Jest is a delightful JavaScript Testing Framework with a focus on simplicity. It works with projects using: Babel, TypeScript, Node, React, Angular, Vue and more	https://jestjs.io/

Ops	testinfra	Test	With Testinfra you can write unit tests in Python to test actual state of your servers configured by management tools like Salt, Ansible, Puppet, Chef and so on.	https://testinfra.readthedocs.io/en/latest/index.html

Ops	bashunit	Test	bashunit is a comprehensive and lightweight testing framework for Bash, focused on the development experience. It boasts hundreds of assertions and functionalities like spies, mocks, providers and more, offers concise and clear documentation, and has a very active community.	https://github.com/TypedDevs/bashunit



Veille technologique


Lié à	Technologie	Catégorie	Description	URL	Notes	Avantages	Inconvénients	Mise à jour

Alpine Linux est une distribution Linux légère et sécurisée, conçue pour les environnements de production. Elle est basée sur le noyau Linux et utilise le gestionnaire de paquets APK pour gérer les logiciels installés.	https://www.alpinelinux.org/	Pourrait être intéressant pour alléger la taille des images des conteneurs applicatifs.	- Plus « léger » que Debian
- Mieux adapté aux environnements conteneurisés que Debian	- Compatibilité (non basé sur glibc mais musl)	18/04/24

Rust est un langage de programmation open source conçu pour la performance et la sécurité. Il vise à offrir une alternative aux langages de programmation système traditionnels tels que C et C++, en fournissant une gestion avancée de la mémoire et une prévention des erreurs courantes telles que les dépassements de tampon.	https://www.rust-lang.org/	Pourrait être intéressant pour optimiser les temps de calcul sur les algorithmes critiques de l’application.	- Plus performant
- Meilleure compatibilité avec les librairies C/C++	- Courbe d'apprentissage élevé
- Compilation croisée complexe	18/04/24
	Jenkins	CI/CD	Jenkins est un outil open source d'intégration continue et de livraison continue. Il permet d'automatiser le processus de développement, de test et de déploiement d'applications, en fournissant une interface web pour la configuration et la gestion des pipelines de développement. 	https://www.jenkins.io/	Pourrait être intéressant pour exécuter les tests unitaires de nos applicatifs de manière automatisée.	N/A	N/A	18/04/24
	git	CI/CD	git is a distributed version control software system that is capable of managing versions of source code or data. It is often used to control source code by programmers who are developing software collaboratively.	https://git-scm.org	Plus rapide et plus efficace que FTP	- rapide
- efficace	- compliqué	23/10/25
	GitHub action	CI/CD	GitHub Actions allows building continuous integration and continuous deployment pipelines for testing, releasing and deploying software without the use of third-party websites/platforms.	https://github.com	Intégré aux dépôts privés de GitHub	- relativement facile à mettre en oeuvre	- dépend de Github	23/10/25


Propositions

En utilisant git, les programmeurs peuvent collaborer ensemble harmonieusement. Github actions permet ensuite de déployer automatiquement le code sur les serveurs de test et de productions en appliquant les tests du code.