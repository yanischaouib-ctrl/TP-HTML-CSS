# Exercice 1.1 — Mise en place d’un serveur local

## Choix de l’environnement

J’ai choisi de réaliser les exercices sur un serveur local avec XAMPP
sous Windows, conformément à la possibilité indiquée dans le cours.

XAMPP est installé dans le dossier C:\xampp.
Mon projet se trouve dans C:\xampp\htdocs\TP-HTML-CSS.

## Vérifications effectuées

- J’ai démarré Apache depuis le panneau de contrôle XAMPP.
- J’ai ouvert la page d’accueil à l’adresse http://localhost/.
- J’ai démarré le module nommé « MySQL » dans le panneau XAMPP.
- J’ai ouvert phpMyAdmin à l’adresse http://localhost/phpmyadmin/.
  L’interface indique que le serveur de base de données est MariaDB.
- J’ai vérifié que ma page Minecraft s’affiche à l’adresse :
  http://localhost/TP-HTML-CSS/exercice-2/index.html.

Pour ces vérifications, j’ai utilisé les interfaces graphiques de
Windows et de XAMPP, sans saisir de commande dans un terminal.

## Captures et résultats observés

### Capture 1 — Démarrage des services

![Panneau XAMPP montrant Apache et le module MySQL démarrés](captures/services-demarres.png)

Le panneau de contrôle XAMPP affiche Apache et le module nommé
« MySQL » sur fond vert, avec le statut « running ».
Cette capture montre que les deux services sont démarrés.

### Capture 2 — Test de la page d’accueil locale

![Page d’accueil XAMPP accessible sur localhost](captures/accueil-localhost.png)

La page d’accueil XAMPP s’affiche à l’adresse
http://localhost/dashboard/.
Ce test confirme que le serveur Apache répond dans le navigateur.

### Capture 3 — Accès à l’administration de la base

![Interface phpMyAdmin connectée au serveur MariaDB local](captures/phpmyadmin.png)

phpMyAdmin s’ouvre à l’adresse http://localhost/phpmyadmin/.
L’interface indique que le serveur de base de données est MariaDB.
Cette capture montre que l’outil d’administration accède au serveur.

### Capture 4 — Affichage de ma page personnelle

![Page Minecraft vu par Yanis accessible par le serveur local](captures/page-minecraft-localhost.png)

Ma page « Minecraft vu par Yanis » s’affiche à l’adresse
http://localhost/TP-HTML-CSS/exercice-2/index.html.
Ce test confirme que ma page est accessible par le serveur local,
et pas uniquement par ouverture directe du fichier HTML.

## Dépôt GitHub

Adresse de mon dépôt :
https://github.com/yanischaouib-ctrl/TP-HTML-CSS
Le dépôt est actuellement privé. L’accès du professeur reste à
organiser selon les indications de Moodle ou ses instructions.

J’y ai déposé ma première page HTML, mon compte rendu de mise en
place du serveur local, les quatre captures de fonctionnement
et mon fichier de suivi des consignes.

## Aide utilisée

J’ai été accompagné par Perplexity pour les vérifications du serveur
local et la préparation de cette première trame de compte rendu.
Les prompts et les réponses utilisés sont à conserver avec les
traces d’aide IA.