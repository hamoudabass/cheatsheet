# La base des bases (À taper dans le terminal)
Avant d'entrer dans tmux, tu le gères depuis ton terminal classique :

Commande                        Action
tmux                            Lancer une nouvelle session tmux anonyme
tmux new -s <nom>               Créer une session avec un nom précis (ex: dev, bara)
tmux attach -t <nom>            Se reconnecter à une session existante (ou juste tmux a)
tmux ls                         Lister toutes les sessions qui tournent en arrière-plan
tmux kill-session -t <nom>      Fermer complètement une session spécifique

# Diviser ton écran (Les Panes / Panneaux)
C'est l'essence même de tmux : découper ton terminal en plusieurs morceaux.

Rappel : Appuie d'abord sur Ctrl + b, relâche, puis tape la touche indiquée.

´´´bash
% : Diviser l'écran verticalement (gauche / droite).

" : Diviser l'écran horizontalement (haut / bas).

Flèches directionnelles : Naviguer d'un panneau à l'autre.

x : Fermer le panneau actuel (demande confirmation).

z : Passer le panneau actuel en plein écran (Zoom). Réappuie sur Ctrl + b puis z pour revenir au découpage.

space : Changer automatiquement la disposition des panneaux (grille, lignes, colonnes).
´´´

# Gérer les Onglets (Les Windows / Fenêtres)
Si ton écran est trop encombré, tu peux créer de grands onglets invisibles en bas de ton écran.

´´´bash
c : Créer une nouvelle fenêtre (onglet).

, : Renommer la fenêtre actuelle (très utile pour s'y retrouver).

n : Aller à la fenêtre next (suivante).

p : Aller à la fenêtre previous (précédente).

0 à 9 : Aller directement à la fenêtre numéro X.

w : Afficher une liste visuelle interactive de toutes les fenêtres et sessions pour naviguer avec les flèches.
´´´

# Se détacher (Le super-pouvoir du serveur)
Tu as lancé un script Python ou un serveur de développement et tu veux éteindre ton terminal graphique sans couper le script ?

´´´bash
d : Détacher la session. Tu retournes sur ton terminal normal. Tmux continue de tourner en tâche de fond comme si de rien n'était. Tu pourras taper tmux a plus tard pour tout retrouver intact.
´´´
