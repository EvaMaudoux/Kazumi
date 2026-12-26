# Kazumi

Ouvrir index.html dans un navigateur après extraction du dossier. Maquette locale de Kazumi avec profils simulés, exemples fictifs, widgets et formulaires simplifiés. Le stockage dépend du navigateur et du chemin du fichier. Les données réelles attendront la connexion, les droits serveur et les sauvegardes. Le cahier des charges décrit la cible complète.

- [Plan complet des pages](docs/NAVIGATION.md)
- [Cahier des charges](docs/PRODUIT.md)
- [Architecture et tests](docs/TECHNIQUE.md)
- [Illustrations et palette](docs/STYLE.md)

## Décisions de conception

La navigation sur ordinateur associe une barre latérale compacte à gauche et une sous-navigation horizontale. Les grands widgets ouvrent en plein écran et les petits en superposition. La disposition est personnelle sur le QG et toutes les pages communes. Chaque widget ouvre sa fiche source et retrouve sa vue à la fermeture. Retirer un widget conserve ses données. Les réglages du profil donnent accès aux thèmes, notifications, catégories, imports et sauvegardes. Une catégorie renommée conserve son identifiant et son historique. Les réglages communs sont accessibles aux deux membres.

Le bouton + crée un contenu. Le crayon gère les widgets. Dans un widget, le lien d’ajout précise l’objet créé. Les raccourcis récents respectent aussi les droits de la personne connectée.

Les catégories de quêtes répondent à « Dans quel domaine ? » (Admin, Kaz, Entretien, Les bébés chats, Boulot, Perso). Proposition pour les autres informations : une quête peut appartenir à un projet, avoir une fréquence ou une saison et provenir d’un stock. Ces propriétés se combinent. Exemple : recommander le foin relève des « Bébés chats », vient des stocks et se recalcule après achat. Obi-Wan est une femelle, Yuki un mâle.

## Parcours à vérifier

| Action | Résultat attendu |
|---|---|
| Eva retire la liste de courses de Miam-miam | Gou garde son widget. Eva peut le réafficher et retrouver la liste à jour. |
| Eva déplace un widget sur son QG | Gou conserve sa disposition. Les factures communes restent identiques. |
| Gou consulte Player Eva | Il lit les éléments visibles, dont le cycle selon la règle personnelle. Seule Eva peut modifier cette page. |
| Eva crée une wishlist surprise | Seule Eva y accède, y compris via recherche, liens directs, exports et notifications. |
| Gou modifie une dépense Usagi | La transaction Lapins et les totaux de La Moula changent une seule fois. |
| Trois recettes nécessitent 2, 3 et 1 œufs | Total 6 avant déduction du stock. Retirer la deuxième recette laisse 3 œufs et les ajouts manuels. |
| Un paquet de foin dure 35 jours et arrive en 7 jours | À partir de la date d’achat, une quête de commande apparaît au plus tard à J+28. Un seul rappel lié dans Koiffé ?. |
| Une facture prévue est réglée | Le paiement est rapproché et la prévision cesse de déduire cette échéance. |
| La personne qui garde les lapins reçoit un lien | Proposition de lien expirant et révocable limité aux consignes et contacts sélectionnés. |

## Ordre de réalisation

1. Connexion des deux profils, droits, sauvegarde et restauration, widgets, ajout global, QG, Koiffé ?, quêtes, stocks et Docs.
2. Miam-miam, La Moula et Usagi.
3. Wishlists et Nous deux, puis Bibliothèque, Sport, Mangathèque, Gaming, Animés et The HELL cycle.

La configuration des succès et les quêtes secondaires restent à préciser. Les montants, exemples de tâches et XP sont illustratifs. Les essais utilisent des données fictives isolées.



## Essai de personnalisation

Le crayon ouvre le mode édition. Glisser les cartes à la souris ou utiliser la poignée au toucher et les flèches du clavier sur la poignée. Les tailles proposées sont 1 × 1, 2 × 1 et 2 × 2. La grille comble les espaces avec les cartes disponibles. Le crayon de chaque carte permet de choisir son format et sa couleur pour le profil actif. Les couleurs sont proposées au départ. Dès le premier choix manuel, les couleurs de cette page sont figées pour ce profil. Les nouveaux widgets reçoivent une couleur sans modifier les autres. Les quatre pastilles proposent crème, ambre, vert forêt et bordeaux. En sombre, la crème reste disponible manuellement. Les cartes utilisent des accents communs. Essai de Poppins Light pour le contenu des widgets, Poppins Regular pour les détails, Josefin Sans pour la navigation, le logo et les titres et Oooh Baby pour les messages et leur signature. Conserver le répertoire fonts avec ses licences. Le menu + regroupe les formulaires de démonstration par onglet.

## Nouvelle piste visuelle du QG

Le bandeau familial est suivi d’un accueil personnalisé et de deux raccourcis pour les événements et les quêtes du jour. L’agenda présente les sept prochains jours. L’horloge est disponible dans le catalogue. Le fond ivoire ou chocolat accompagne les cartes colorées dans les deux thèmes.

Chaque Player propose En vrac, Sommeil et Humeur. Une pensée peut devenir une quête commune après confirmation. Les résolutions et leurs étapes sont dans La Kaz, sous Quêtes & succès. Ces widgets sont aussi disponibles dans le catalogue du QG. Le suivi du sommeil mesure l’intervalle déclaré entre coucher et réveil, sur une nuit. Les données de démonstration sont uniquement locales.





## Détails du QG

Chaque type de widget a un seul motif fixe. Dans le catalogue, la recherche ignore les accents. Tout ajouter ajoute uniquement les widgets manquants de la page pour le profil actif. Avec un filtre, l’ajout groupé se limite aux résultats. Le vert forêt retenu pour cet essai est #1D4125. Le format, la position et la teinte restent personnels. Le compteur de quêtes inclut uniquement les quêtes datées du jour. Une quête sans date reste dans la liste.

Josefin Sans habille le logo, la navigation, la date et les titres, dont la salutation. Poppins sert au contenu. La salutation reprend la police et la graisse du logo, avec de grandes initiales et de petites capitales. En dessous, « Un coup d’œil au terrier… » apparaît en crème avec trois points ambre. Oooh Baby est réservé aux petits mots signés.

Sur le QG uniquement, Petit mot du jour affiche un message tiré au sort parmi ceux créés à la date locale actuelle. À liste inchangée, le tirage reste stable au rechargement. Les messages sans date restent accessibles dans Nous deux. Le mode automatique privilégie l’ambre pour les quêtes. Les contenus foncés emploient le brun #351D14.
Le bandeau familial reste la grande illustration du QG. Dans Usagi, le bandeau occupe toute la largeur du contenu. Le mur ensoleillé prolonge le décor sur les écrans larges. Les cartes suivent la grille du QG à partir de la gauche, 20 à 32 px sous le bandeau. Les autres rubriques pourront accueillir des illustrations de formats variés, y compris verticales.

Les illustrations horizontales vont bord à bord, sans arrondis. Les futures illustrations verticales occuperont toute la hauteur disponible. La marge latérale de la salutation festonnée vaut la moitié de celle de la grille. La frise bordeaux à cœurs ambre ferme chaque page au-dessus de la navigation mobile.








## État de la livraison
Maquette validée. Le manifeste et les icônes sont prêts pour un futur hébergement HTTPS. Aucun service worker ni cache hors ligne. Les profils sont simulés et les données de démonstration restent dans le navigateur. Ne jamais saisir de données sensibles ici. Supabase Free retenu, aucune instance connectée. Avant mise en service, tester installation iPhone, authentification, autorisations, sauvegardes et alerte à cinq jours.
