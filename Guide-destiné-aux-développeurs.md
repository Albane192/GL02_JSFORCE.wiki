# Organisation du programme
Le programme est contenu dans le dossier GL02_JSFORCE. Ce dossier comporte plusieurs parties explicitées ci-dessous.  
### GL02_JSFORCE/  
└── Dossier "docs"  
└────── Fichier "testdoc.js"  (fichier de test inutilisé)  
└── Dossier "node_modules"   (contient les dépendances installées via npm)  
└── Dossier "src"  (contient tout le code source du projet)  
└────── Dossier "cli"   (interface en ligne de commande)  
└────────── Fichier "index.js"   (point d'entrée du CLI)  
└────────── Fichier "test.js"  (fichier de test pour les commandes)  
└────── Dossier "core"  (contient les fonctionnalités du logiciel)  
└────────── Fichier "commands.js"  (contient les commandes CLI implémentées)  
└────────── Fichier "cru-quality.js"  (contrôle qualité des données CRU)  
└────────── Fichier "cru-queries.js"  (fonctions qui interrogent les données CRU depuis les fichiers JSON)  
└────────── Fichier "scheduler.js"  (gère la gestion des salles et réservation)  
└────── Dossier "data"  (fichiers de données JSON)  
└────────── Fichier "cours.json"  (liste des cours créé via CLI)  
└────────── Fichier "cru-cours.json"  (cours provenant de l'import CRU)  
└────────── Fichier "cru-slots.json"  (créneaux horaires CRU)  
└────────── Fichier "enseignants.json"  (informations sur les enseignants)  
└────────── Fichier "groupes.json"  (informations sur les groupes)  
└────────── Fichier "reservations.json"  (liste des réservations effectuées)  
└────────── Fichier "salles.json"  (informations sur les salles)  
└────────── Fichier "users.json"  (informations sur les utilisateurs)  
└────── Dossier "export"  (génération de fichiers)  
└────────── Fichier "cru-ical.js"  (export des cours CRU vers iCalendar)  
└────────── Fichier "cru.js"  (export des cours CRU vers iCalendar)  
└────────── Fichier "ical.js"  (export des réservations CRU vers iCalendar)  
└────────── Fichier "test.js"  (tests pour les exports)  
└────── Dossier "import"  (imports de fichiers)  
└────────── Fichier "cru-official.js"  (import de fichier CRU et conversion JSON)  
└────── Dossier "utils"  (fonctions utilitaires)  
└────────── Fichier "datetime.js"  (formatage des dates)  
└────────── Fichier "storage.js"  (lecture et écriture des fichiers JSON)  
└────────── Fichier "users.js"  (gestion utilisateurs)  
└────── Fichier "current-user.txt"  (utilisateur actuellement connecté stocké)  
└────── Fichier "index.js"  (entrée complémentaire CLI)  
└── Dossier "tests"  (tests unitaires)  
└────── Fichier "cru-quality.test.js"  (détection de conflits et test qualité)  
└────── Fichier "datetime.test.js"  (test formatage dates)  
└────── Fichier "user.test.js"  (test gestion des utilisateurs et rôles)  
└── Fichier "edt.cru"  (emploi du temps)  
└── Fichier "package.json"  (configuration du projet)  
└── Fichier "package-lock.json"  (version fixe des dépendances)  
└── Fichier "README.md"  (documentation générale)  

# Commandes (spécifications)
## Se connecter 
SPEC_1 : Le logiciel permet de se connecter en tant qu'étudiant, enseignant ou membre administratif avec un mot de passe :<br>
`sru login <id> <mdp>`

## Consulter des informations
Le logiciel permet la consultation de la liste des salles :<br>
`sru list salles`<br>
Le logiciel permet la consultation de la liste des réservations :<br>
`sru list reservations`<br>
SPEC_2 : Le logiciel permet la consultation d’informations pour un cours en particulier :<br>
`sru cours-info <idCours>`<br>
SPEC_3 : Le logiciel permet la consultation d’informations pour une salle en particulier :<br>
`sru salle-info <salle> <start> <end>`<br>

## Recherche de salles libres
SPEC_4 : Le logiciel permet l'affichage des salles libres selon un créneau et la capacité :<br>
`sru find-salle <capacité> <start> <end>`<br>

## Réserver une salle
SPEC_5 : Le logiciel permet la réservation de salles sur un créneau :<br>
`sru reserve <salle> <start> <end> --prof X --groupe Y --cours Z`<br>
Le logiciel permet la suppression d'une réservation (seulement si l'utilisateur est admin):<br>
`sru delete reservation <id>` <br>

## Statistiques et visualisation 
SPEC_6 : Le logiciel permet la visualisation d'un classement des salles par capacité d’accueil :<br>
`sru stats-capacite`<br>
SPEC_7 : Le logiciel permet la visualisation synthétique du taux d’occupation des salles (seulement si l'utilisateur est admin) :<br>
`sru stats-occupation <start> <end>` <br>

## Commandes CRU
SPEC_8 : Le logiciel permet l'export et l'intégration de l’emploi du temps :<br>
`sru import cru <file>` (seulement si l'utilisateur est admin)<br>
`sru cru-cours-info <UV>`<br>
`sru cru-salle-info <salle>`<br>
`sru cru-export-ical <UV> <d1> <d2>` [ics]<br>
`sru cru-check-conflicts` (seulement si l'utilisateur est admin)<br>


# Pistes d'évolution à moyen terme  
Ce logiciel a pour objectif d'être mis en place à l'Université centrale de la République de Sealand. L'équipe en charge de l'évolution et de la maintenance du logiciel rédige ainsi ce guide pour permettre aux futurs développeurs de reprendre le travail de manière efficace et compréhensible pour assurer la pérennité du projet.  
### Maintenance   
Les futurs développeurs devront rester alertes quant aux éventuelles modifications à faire (par exemple à la rentrée, avec l'ajout ou la suppression d'un cours et l'arrivée de nouveaux utilisateurs à enregistrer dans le système).  
### Evolutions fonctionnelles  
Actuellement, l'accès au logiciel se fait grâce à une interface de ligne de commande, mais une interface web serait plus pratique pour gérer davantage de données de manière plus visuelle.  
### Sécurité  
Actuellement, aucun système de sécurité n'a été mis en place, hormis le fait d'authentifier l'utilisateur. Le mot de passe est cependant renseignée directement dans le code de l'application. Pour améliorer cette sécurité, il serait pertinent de développer un système plus sûr.  

