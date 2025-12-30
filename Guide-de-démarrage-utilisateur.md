# Présentation du logiciel
Suite à la demande de l'Université centrale de la République de Sealand, un outil de gestion des salles de cours et de suivi d'occupation de ces salles a été développé.

# Installation
Il faut avoir une version de Node.js récente (au moins Node.js 20).
Pour faire tourner le logiciel, cloner le projet git dans un environnement de développement comme Visual Studio Code :
git clone https://github.com/Albane192/GL02_JSFORCE.git 
Ensuite, il faut effectuer les commandes suivantes pour installer les packages nécessaires : 
cd GL02_JSFORCE/
npm install
npm link
npm install vega vega-lite canvas

# Fonctionnalités principales
L'utilisateur peut, selon son statut, accéder à plusieurs données et fonctionnalités.
Tout utilisateur peut consulter des informations sur des salles ou des cours. Il peut également réserver une salle. Un fichier .ics peut être créé pour importer des réservations de salles ou des cours dans son logiciel de calendrier personnel local.
En plus, un enseignant peut réserver ou changer de salle pour un cours qu'il enseigne.
Aussi, un administrateur peut supprimer des réservations de salles et accéder à des statistiques visuelles du taux d'occupation des salles sur une période donnée.

# Utilisation
## Se connecter 
Le logiciel permet de se connecter en tant qu'étudiant, enseignant ou membre administratif avec un mot de passe (SPEC_1):<br>
`sru login <id> <mdp>`

## Consulter des informations
Le logiciel permet la consultation de la liste des salles :<br>
`sru list salles`<br>
Le logiciel permet la consultation de la liste des réservations :<br>
`sru list reservations`<br>
Le logiciel permet la consultation d’informations pour un cours en particulier (SPEC_2):<br>
`sru cours-info <idCours>`<br>
Le logiciel permet la consultation d’informations pour une salle en particulier (SPEC_3):<br>
`sru salle-info <salle> <start> <end>`<br>

## Recherche de salles libres
Le logiciel permet l'affichage des salles libres selon un créneau et la capacité (SPEC_4):<br>
`sru find-salle <capacité> <start> <end>`<br>

## Réserver une salle
Le logiciel permet la réservation de salles sur un créneau (SPEC_5):<br>
`sru reserve <salle> <start> <end> --prof X --groupe Y --cours Z`<br>
Le logiciel permet la suppression d'une réservation (seulement si l'utilisateur est admin):<br>
`sru delete reservation <id>` <br>

## Statistiques et visualisation 
Le logiciel permet la visualisation d'un classement des salles par capacité d’accueil (SPEC_6):<br>
<br>
Le logiciel permet la visualisation synthétique du taux d’occupation des salles (seulement si l'utilisateur est admin) (SPEC_7):<br>
`sru stats-occupation <start> <end>` <br>

## Commandes CRU
Le logiciel permet l'export et l'intégration de l’emploi du temps (SPEC_8) :<br>
`sru import cru <file>` (seulement si l'utilisateur est admin)<br>
`sru cru-cours-info <UV>`<br>
`sru cru-salle-info <salle>`<br>
`sru cru-export-ical <UV> <d1> <d2>` [ics]<br>
`sru cru-check-conflicts` (seulement si l'utilisateur est admin)<br>


