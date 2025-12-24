-> Décrire les principales fonctions du logiciel
# Présentation du logiciel
Suite à la demande de l'Université centrale de la République de Sealand, un outil de gestion des salles de cours et de suivi d'occupation de ces salles a été développé.

# Installation
Il faut avoir une version de Node.js récente (au moins Node.js 20).
Pour faire tourner le logiciel, cloner le projet git dans une application comme Visual Studio Code :
git clone https://github.com/Albane192/GL02_JSFORCE.git 
Ensuite, il faut effectuer les commandes les suivantes pour installer des packages : 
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
Ecrire les commandes suivantes dans le terminal : 
sru login <id> <mdp>

## Consulter des informations
sru list salles
sru list reservations
sru salle-info <salle> <start> <end>
sru cours-info <idCours>

## Réserver une salle
sru reserve <salle> <start> <end> --prof X --groupe Y --cours Z
sru delete reservation <id> (seulement si l'utilisateur est admin)

## Recherche de salles libres
sru find-salle <capacité> <start> <end>

## Statistiques sur le taux d'occupation des salles
sru stats-occupation <start> <end> (seulement si l'utilisateur est admin)

## Commandes CRU
sru import cru <file> (seulement si l'utilisateur est admin)
sru cru-cours-info <UV>
sru cru-salle-info <salle>
sru cru-export-ical <UV> <d1> <d2> [ics]
sru cru-check-conflicts (seulement si l'utilisateur est admin)


