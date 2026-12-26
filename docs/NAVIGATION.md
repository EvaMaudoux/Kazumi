# Kazumi — structure des pages

## Navigation et personnalisation validées

Sur ordinateur, une barre latérale gauche compacte contient QG, Koiffé ?, La Kaz, La Moula et Le Terrier, dans cet ordre. Les sous-onglets apparaissent horizontalement dans la page active. QG et Koiffé ? utilisent directement leur contenu. Les boutons mois, semaine et jour changent la vue du calendrier.

Les grands widgets ouvrent leur contenu en plein écran. Les petits ouvrent une fenêtre superposée. Exemple proposé pour Miam-miam : ouvrir le carnet de recettes en plein écran et afficher la fiche rapide d’un article de courses en superposition. Fermer ramène à la vue et à la position précédentes.

Chaque personne choisit les widgets visibles, leur ordre et leurs dimensions sur son QG et sur chacune des pages communes. Retirer un widget modifie uniquement la disposition de la personne connectée. Le contenu commun reste consultable et modifiable par les deux membres. Chaque Player conserve ses règles de consultation et de confidentialité.

## Arborescence

**[ONGLET]** barre de navigation principale · **[SOUS-ONGLET]** barre de sous-navigation · **[WIDGET]** bloc sur une page · *vues* modes d’affichage du widget · *sections* parties du widget ouvert.

**Espaces** · 🤝 commun, consultable et modifiable par Eva et Gou · 👤 personnel, modifiable par son titulaire et consultable par l’autre · 🔒 privé, visible uniquement par son auteur. Ces pictogrammes servent à lire le plan. L’application emploie des icônes au trait.

```text
Kazumi
│
├── Éléments présents sur toutes les pages
│   ├── Bouton « + » global          onglet → sous-onglet → type → formulaire propre à ce type
│   │                                 s'ouvre au bon endroit selon la page · ajouts récents en haut
│   ├── Bouton « Personnaliser »     mode édition : déplacer, redimensionner, supprimer, ajouter
│   │                                 un widget (catalogue limité aux widgets autorisés sur la page)
│   └── Étiquette d'espace           « Eva » / « Gou » / « Nous deux » + cadenas si privé
│
├── [ONGLET] QG                      🤝/👤 propre à chacun · reprend des widgets d'ailleurs, sans données à lui
│   └── [WIDGET] au choix parmi tous les widgets de l'app, ou leur version mini
│        ex. : Résumé de la journée, À ne pas oublier, Événements, Quêtes du moment,
│        Menu de la semaine, Liste de courses, Reste à vivre, Factures à venir,
│        Dépenses de la semaine, Prochaine séance, Lecture en cours,
│        Prochaine escapade, Stocks à recommander
│
├── [ONGLET] Koiffé ?                🤝
│   ├── [WIDGET] Calendrier          vues : mois / semaine / jour
│   │                                 glisser-déposer · attribution Eva / Gou / deux · récurrence
│   │                                 lieux · rappels · pièces jointes · couleurs par personne
│   │                                 et catégorie · reçoit automatiquement factures, sport,
│   │                                 véto, quêtes, voyages · synchro Google Calendar (option)
│   └── [WIDGET] Événements          ajout + événements à venir
│
├── [ONGLET] La Kaz                  🤝
│   ├── [SOUS-ONGLET] Miam-miam
│   │   ├── [WIDGET] Carnet de recettes    vues : toutes / favorites
│   │   │                                   import d'un site (lecture auto) ou d'Instagram (légende collée)
│   │   │                                   fiche recette : photo, source, portions, temps,
│   │   │                                   ingrédients, étapes, étapes TM5, notes, catégorie
│   │   │                                   → ajouter au menu / à la liste de courses
│   │   ├── [WIDGET] Menu de la semaine    recettes, repas libre, restes, commande, resto
│   │   │                                   génère la liste de courses
│   │   ├── [WIDGET] Liste de courses      vues : globale (quantités cumulées) / par recette (+ « En plus »)
│   │   │                                   temps réel · rayons · retirer une recette entière
│   │   │                                   déduit le garde-manger · prix estimé (dernier prix saisi)
│   │   └── [WIDGET] Garde-manger          frigo, congélateur, placards
│   ├── [SOUS-ONGLET] Quêtes & succès
│   │   ├── [WIDGET] Quêtes principales    catégories · sous-tâches · documents · échéance (facultative)
│   │   │                                   priorité · rappels · durée · énergie · responsable · fréquence
│   │   ├── [WIDGET] Quêtes secondaires    (à voir plus tard)
│   │   ├── [WIDGET] Succès & XP           XP coopératifs · niveau commun de la maison · récompenses
│   │   └── [WIDGET] À ne pas oublier      quêtes urgentes, en retard ou oubliées (surtout pour le QG)
│   ├── [SOUS-ONGLET] Stocks
│   │   └── [WIDGET] Stocks                foin, pellets, mazout, litière, croquettes…
│   │                                       dernier achat + durée + délai de livraison
│   │                                       → quête « Recommander » + rappel au calendrier
│   │                                       gros achats reliés aux Provisions
│   └── [SOUS-ONGLET] Docs
│       ├── [WIDGET] Documents             stockage unique de l'app · fichiers + liens · étiquettes
│       └── [WIDGET] Contacts utiles       propriétaire, plombier, véto, assurance…
│
├── [ONGLET] La Moula                🤝
│   ├── [SOUS-ONGLET] Vue d'ensemble
│   │   ├── [WIDGET] Reste à vivre prévisionnel   solde − factures − courses − épargne prévue
│   │   ├── [WIDGET] Budget mensuel               vues : mois / comparaison / année
│   │   └── [WIDGET] Graphiques des dépenses      par catégorie, dans le temps
│   ├── [SOUS-ONGLET] Transactions
│   │   ├── [WIDGET] Liste des transactions       CRUD · catégories · justificatif · qui a payé
│   │   │                                          virements · recherche · filtres · import / export
│   │   └── [WIDGET] Import intelligent           CSV Argenta / Revolut · colonnes reconnues
│   │                                              catégorisation proposée · doublons · aperçu
│   │                                              règles apprises par marchand
│   ├── [SOUS-ONGLET] Comptes
│   │   ├── [WIDGET] Comptes                      courants, Revolut, espèces (avec titulaire)
│   │   └── [WIDGET] Historique des soldes
│   ├── [SOUS-ONGLET] Factures & abonnements
│   │   ├── [WIDGET] Factures                     montant · échéance · statut · responsable · contrat
│   │   ├── [WIDGET] Abonnements                  fréquence · montant · échéance · responsable · contrat
│   │   └── [WIDGET] Compteurs d'énergie          relevés · graphique de consommation · liés aux factures
│   └── [SOUS-ONGLET] Épargne
│       ├── [WIDGET] Comptes épargne
│       └── [WIDGET] Provisions                   mazout, pellets, véto, taxe déchets, La Réunion, imprévus
│
└── [ONGLET] Le Terrier
    ├── [SOUS-ONGLET] Player Eva     👤 Eva modifie · Gou consulte
    ├── [SOUS-ONGLET] Player Gou     👤 Gou modifie · Eva consulte
    │   Widgets perso autorisés (chacun choisit les siens) :
    │   ├── [WIDGET] Wishlist        🔒 photo · prix · lien · priorité · notes · acheté ou non
    │   │                             wishlists privées pour les surprises
    │   │                             reçoit les wishlists de la Bibliothèque et de Gaming
    │   ├── [WIDGET] Bibliothèque    vues : étagère illustrée / collection
    │   │                             ajout par scan ISBN · fiche livre (progression, avis)
    │   │                             sections : Statistiques · Wishlist de livres
    │   ├── [WIDGET] Mangathèque     collection perso · notation · favoris
    │   │                             section : Tomes manquants
    │   ├── [WIDGET] The HELL cycle  Eva uniquement
    │   │                             sections : Calendrier menstruel · Suivi quotidien · Statistiques
    │   │                             import JSON Flo
    │   ├── [WIDGET] Sport et bien-être   mode téléphone
    │   │                             sections : Profil · Programmes · Séance en cours
    │   │                             · Historique & progression · séances envoyées au calendrier
    │   ├── [WIDGET] Gaming          sections : Bibliothèque de jeux (plateformes, filtres)
    │   │                             · En cours (solo / avec l'autre) · Terminés · Wishlist de jeux
    │   └── [WIDGET] Animés          sections : Mes listes (statuts, épisodes, note /10) · Catalogue
    │
    ├── [SOUS-ONGLET] Nous deux      🤝
    │   ├── [WIDGET] Tableau de post-it      mots, souvenirs, photos · style fait main
    │   ├── [WIDGET] Compteurs de jours      rencontre, mise en couple, départ à La Réunion…
    │   ├── [WIDGET] Voyages & escapades     compte à rebours · budget · valise · itinéraire
    │   ├── [WIDGET] Idées de dates
    │   ├── [WIDGET] Restos à tester
    │   ├── [WIDGET] Road trips
    │   ├── [WIDGET] Générateur de soirées   budget + humeur · pioche dans dates et restos
    │   ├── [WIDGET] Mangathèque commune     collection commune · tomes manquants
    │   └── [WIDGET] Wishlist Maison
    │
    └── [SOUS-ONGLET] Usagi          🤝
        ├── [WIDGET] Fiche Obi-Wan / Fiche Yuki   photo, nom, poids actuel, race
        ├── [WIDGET] Courbe de poids
        ├── [WIDGET] Santé                         véto, vaccins, traitements, bobos, opérations
        ├── [WIDGET] Documents vétérinaires        vue filtrée de Docs
        ├── [WIDGET] Coordonnées du vétérinaire    vue filtrée de Contacts utiles
        ├── [WIDGET] Routines & stocks             foin (Stocks) + litière tous les 3-4 jours (quête)
        ├── [WIDGET] Dépenses & budget             vue filtrée des transactions « Lapins »
        ├── [WIDGET] Mood & notes du jour          humeur + note par lapin et par jour
        ├── [WIDGET] Fiche gardien                 page partagée par lien, sans compte
        └── [WIDGET] Wishlist lapins
```

