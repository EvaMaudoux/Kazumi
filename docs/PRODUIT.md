# Kazumi

## Cahier des charges fonctionnel

## Principes

### Architecture

Sur ordinateur, les cinq onglets occupent une barre latérale gauche compacte. La sous-navigation est horizontale dans la page. Chaque membre personnalise la disposition du QG et des pages communes indépendamment. Le contenu commun est partagé entre Eva et Gou.
- **Onglet** : une entrée de la barre de navigation principale.
- **Sous-onglet** : une entrée de la barre de sous-navigation propre à un onglet.
- **Widget** : un bloc affiché sur une page.

Chaque widget a deux états :
- **Réduit** : un bloc sur la page, qui montre l'essentiel.
- **Ouvert** : les grands widgets passent en plein écran, les petits ouvrent une fenêtre superposée.

Un widget peut avoir plusieurs **vues** : ce sont des boutons qui changent son affichage (par exemple mois / semaine / jour), pas des pages. Les plus gros widgets sont aussi découpés en **sections** (par exemple, les statistiques de la Bibliothèque).

Un même widget peut apparaître sur plusieurs pages. Le QG n'a pas de widgets à lui : on y choisit des widgets qui existent ailleurs dans l'app, ou la version mini des grands widgets (par exemple « Lecture en cours », tirée de la Bibliothèque).

### À qui sont les données

**La règle : tout est commun, sauf les pages Player Eva et Player Gou.**

- **Espaces communs** (La Kaz, La Moula, Koiffé ?, Usagi, Nous deux) : il n'y a qu'un seul jeu de données, que vous voyez et modifiez tous les deux. Si Eva et Gou ont tous les deux le widget Factures sur leur QG, ils voient les mêmes factures. Un élément peut quand même indiquer pour qui il est, ce qui permet de filtrer :
  - un événement est attribué à Eva, à Gou ou aux deux ;
  - une dépense indique qui a payé ;
  - un compte a un titulaire ;
  - une quête a un responsable.
- **Espaces perso** (Player Eva, Player Gou) : les données appartiennent à la personne de l'espace. L'autre peut **consulter** cette page, mais **pas la modifier**.
- **Privé** : c'est une option sur un élément ou une liste, par exemple une wishlist surprise. Seul son auteur la voit, où qu'elle se trouve : ni dans les pages, ni dans la recherche, ni dans les notifications, ni dans les aperçus du QG de l'autre.

**Le QG** affiche les données de l'espace d'origine de chaque widget, sans en créer de nouvelles. Un widget commun montre les données communes. La version mini d'un widget perso montre les données de la personne connectée : tes lectures sur ton QG, les siennes sur le sien.

Pour que ce soit toujours clair à l'écran :
- une **étiquette** dans l'en-tête de chaque widget indique son espace : « Eva », « Gou » ou « Nous deux » ;
- une **icône cadenas** signale ce qui est privé.

### Espaces autorisés pour chaque widget

Chaque widget ne peut être ajouté que dans certains espaces. En mode « Personnaliser », le catalogue ne propose que les widgets autorisés sur la page en cours. Il est donc impossible, par exemple, d'ajouter Factures dans un Player.

| Widget | Player Eva / Gou | Espaces communs | QG |
| --- | --- | --- | --- |
| Wishlist | ✅ | ✅ Nous deux (Maison), Usagi (lapins) | ✅ |
| Bibliothèque | ✅ | ❌ | ✅ (mini) |
| Mangathèque | ✅ | ✅ Nous deux (collection commune) | ✅ (mini) |
| The HELL cycle | ✅ Eva uniquement | ❌ | ✅ (mini) |
| Sport et bien-être | ✅ | ❌ | ✅ (mini) |
| Gaming | ✅ | ❌ | ✅ (mini) |
| Animés | ✅ | ❌ | ✅ (mini) |
| Tous les autres widgets | ❌ | ✅ uniquement dans l'espace où ils sont décrits | ✅ |

### Ajouter du contenu et personnaliser les pages

Il y a trois façons d'ajouter quelque chose, bien distinctes pour ne pas les confondre.

**1. Le bouton « + » global**
C'est un gros bouton rond, en couleur d'accent, toujours visible : en bas à droite sur téléphone, en bas de la barre de navigation sur ordinateur. Son menu suit l'architecture de l'app, jusqu'au type précis :

**Onglet → Sous-onglet → Type → Formulaire de ce type uniquement**

Il n'y a jamais de formulaire générique : chaque type a son propre formulaire, avec ses propres champs.

```text
+
├── Koiffé ?
│   └── Événement
├── La Kaz
│   ├── Miam-miam
│   │   ├── Recette
│   │   ├── Repas au menu
│   │   ├── Article de courses
│   │   └── Produit du garde-manger
│   ├── Quêtes & succès
│   │   └── Quête
│   ├── Stocks
│   │   └── Produit suivi
│   └── Docs
│       ├── Document ou lien
│       └── Contact utile
├── La Moula
│   ├── Dépense
│   ├── Revenu
│   ├── Virement
│   ├── Facture
│   ├── Abonnement
│   ├── Provision
│   └── Relevé de compteur
└── Le Terrier
    ├── Player (celui de la personne connectée)
    │   ├── Envie (wishlist)
    │   ├── Livre
    │   ├── Manga
    │   ├── Jeu
    │   ├── Animé
    │   ├── Séance de sport
    │   └── Saisie du cycle (Eva)
    ├── Nous deux
    │   ├── Post-it
    │   ├── Idée de date
    │   ├── Resto à tester
    │   ├── Road trip
    │   ├── Voyage / escapade
    │   ├── Compteur de jours
    │   ├── Manga (collection commune)
    │   └── Envie pour la maison
    └── Usagi
        ├── Note du jour
        ├── Pesée
        ├── Rendez-vous véto
        ├── Soin / traitement
        └── Envie pour les lapins
```

- Le menu du Player ne montre que les types des widgets que la personne a ajoutés à son espace. On ne peut ajouter que dans son propre Player.
- **Depuis une page**, le menu s'ouvre directement au bon endroit. Par exemple, depuis Miam-miam, on voit tout de suite Recette, Repas au menu, etc.
- **Les ajouts récents** sont affichés en haut du menu, pour y accéder en un clic.
- **Chaque formulaire est court** : seuls les champs essentiels sont affichés, avec un lien « Plus de détails » pour le reste (pièce jointe, récurrence, rappel…).

**2. « Personnaliser » : gérer les widgets d'une page**
Chaque page a un bouton « Personnaliser » (icône crayon) en haut à droite. Il fait passer la page en mode édition : on déplace, redimensionne et supprime les widgets, et des emplacements en pointillés indiquent « Ajouter un widget ». Le catalogue ne propose que les widgets autorisés sur cette page. « Terminé » ramène la page à la normale. En dehors de ce mode, il n'y a aucun « + » pour les widgets. On ne peut personnaliser que son propre Player.

**3. L'ajout dans un widget**
Certains widgets ont leur propre ajout rapide. Il prend toujours la forme d'un lien texte qui dit ce qu'il ajoute : « + Ajouter un article », « + Nouvelle idée ». Jamais de « + » seul.

### Des données reliées, pas de doublons

- **Calendrier** : tout ce qui a une date (factures, séances de sport, rendez-vous véto, échéances de quêtes, voyages…) apparaît automatiquement dans Koiffé ?, sans ressaisie.
- **Tâches récurrentes** : elles passent toutes par les quêtes. La litière, par exemple, est une quête récurrente. Usagi l'affiche, mais n'a pas sa propre version.
- **Argent** : toutes les dépenses sont des transactions de La Moula. Les dépenses des lapins dans Usagi n'en sont qu'une vue filtrée.
- **Documents** : un seul espace de stockage avec des étiquettes. Docs, les documents vétérinaires, les justificatifs et les contrats en sont des vues filtrées.

### Technique

- **Sur téléphone** : l'application sera une **PWA**, c'est-à-dire un site qu'on installe sur le téléphone comme une app, avec des notifications. C'est indispensable pour la salle de sport et pour cocher la liste de courses en magasin.
- **Confidentialité** : elle est assurée par le serveur, et pas seulement par l'affichage. Les données sensibles (finances, cycle) sont protégées et sauvegardées régulièrement.

---

## Onglet : QG (accueil)

Chacun configure son QG avec les widgets qu'il veut, parmi tous les widgets de l'app. Exemples :
- Résumé de la journée
- À ne pas oublier (tâches urgentes et quêtes oubliées, qui remontent automatiquement)
- Événements
- Quêtes du moment
- Menu de la semaine
- Liste de courses
- Reste à vivre
- Factures à venir
- Dépenses de la semaine
- Prochaine séance de sport
- Lecture en cours
- Prochaine escapade
- Stocks à recommander

---

## Onglet : Koiffé ? (agenda)

Le calendrier est une des fonctionnalités principales, à soigner tout particulièrement.

**Widget : Calendrier**, avec trois vues : mois, semaine et jour.
- Glisser-déposer des événements.
- Attribution à Eva, à Gou ou aux deux.
- Notes et pièces jointes.
- Événements récurrents.
- Lieux et adresses.
- Rappels et notifications.
- Anniversaires.
- Rendez-vous médicaux.
- Congés et horaires de travail.
- Échéances administratives.
- Factures, séances de sport, rendez-vous véto, échéances de quêtes et voyages intégrés automatiquement.
- Synchronisation avec Google Calendar envisageable.

Avec des couleurs personnalisées par personne et par catégorie.

**Widget : Événements**
Pour ajouter des événements et voir ceux à venir.

---

## Onglet : La Kaz (maison)

### Sous-onglet : Miam-miam (courses & repas)

**Widget : Carnet de recettes**, avec deux vues : toutes les recettes, et favorites.
Il contiendra l'import de recettes et la liste de toutes les recettes (importées ou ajoutées à la main).
- **Import depuis un site** : la plupart des sites de recettes publient leurs recettes dans un format standard, que l'app peut lire directement.
- **Import depuis Instagram** : Instagram bloque la récupération automatique. On colle donc la légende du post, et l'app la découpe en ingrédients et en étapes.

Un clic sur une recette ouvre sa fiche, qui pourra contenir :
- une photo, un titre et un lien vers la source ;
- le nombre de portions, le temps de préparation et le temps de cuisson ;
- les ingrédients et leurs quantités ;
- les différentes étapes, avec si possible leur version pour le Thermomix TM5 (à saisir à la main, car Cookidoo n'a pas d'API publique) ;
- une note perso, des commentaires et une catégorie de plat.

On pourra glisser une recette dans le menu de la semaine ou dans la liste de courses. On pourra aussi passer par des boutons sur la recette : « Ajouter au menu de la semaine » et « Ajouter à la liste de courses ».

**Widget : Menu de la semaine**
On y glisse nos recettes, et on peut aussi ajouter un repas libre, des restes, une commande ou une sortie au restaurant. Le widget sert de planning des repas, et la liste de courses se génère à partir des repas.

**Widget : Liste de courses**, avec deux vues : globale, et par recette.
Elle sera synchronisée en temps réel, avec les quantités et un classement par rayon.
- **Vue globale** : elle regroupe tout, à partir des recettes ajoutées. Chaque recette a sa propre liste d'ingrédients : si trois recettes demandent respectivement deux, trois et un œuf, l'application ajoute six œufs.
- **Vue par recette** : un bloc par recette, plus une catégorie « En plus » pour les ajouts manuels.

On doit pouvoir retirer d'un coup tous les ingrédients liés à une recette. Par exemple, si finalement on ne veut plus cuisiner telle recette cette semaine, on l'enlève de la liste. On doit aussi pouvoir supprimer un ingrédient ajouté à la volée.

Ce qu'on a déjà au garde-manger est automatiquement déduit de la liste.

Le widget donne aussi une estimation du prix du panier. Il n'existe pas de source fiable pour les prix des supermarchés belges : l'app retient donc le dernier prix saisi pour chaque article.

**Widget : Garde-manger**
Ce qu'on a déjà au frigo, au congélateur et dans les placards.

### Sous-onglet : Quêtes & succès

**Catégories de quêtes**
- Admin
- Kaz
- Entretien
- Les bébés chats
- Boulot
- Perso

**Widget : Quêtes principales**
**Widget : Quêtes secondaires** (à voir plus tard)

Exemples de quêtes :

| Quête | Type |
| --- | --- |
| Prévenir le propriétaire des problèmes constatés | Administration |
| Modifier le titulaire du formulaire de taxe des déchets | Administration |
| Défaire les cartons restants | Maison |
| Customiser les meubles d'occasion | Projet |
| Entretenir le poêle à pellets | Récurrent |
| Nettoyer la chambre des bébés | Entretien |
| Changer la litière | Récurrent |
| Recommander du foin | Stock |
| Changer les draps | Récurrent |
| S'occuper du jardin | Saisonnier |

| Quête | Responsable | Récompense |
| --- | --- | --- |
| Vérifier le changement d'adresse | Eva | +50 XP |
| Vérifier le contrat d'eau | Gou | +30 XP |
| Classer les contrats d'assurance | Ensemble | +40 XP |
| Relever les compteurs | Gou | +20 XP |
| Organiser les documents de la maison | Eva | +50 XP |

Chaque quête pourrait contenir des sous-tâches, des documents, une échéance, une priorité et des rappels. Je trouve important de pouvoir créer une quête sans date limite.

On pourrait aussi indiquer :
- la durée estimée ;
- le niveau d'énergie nécessaire ;
- la priorité ;
- un responsable (facultatif) ;
- une date de rappel ;
- la fréquence ;
- des sous-tâches.

On personnalisera ça plus tard, car il y a moyen d'aller loin.

**Widget : Succès & XP**
Les XP sont coopératifs, pas en compétition. Toutes les quêtes terminées font monter un **niveau commun de la maison**, et les succès débloquent des récompenses à échanger : choisir le resto, un massage, une soirée sans corvée… On voit qui a fait quoi, mais sans tableau des scores entre nous.

**Widget : À ne pas oublier**
Les quêtes urgentes, en retard ou oubliées. Il est surtout prévu pour le QG, où elles remontent automatiquement.

### Sous-onglet : Stocks

**Widget : Stocks**
Le suivi des produits qu'il faut racheter régulièrement : foin, pellets, mazout, litière, croquettes, produits ménagers, etc. Pour chaque produit, on indique :
- la date du dernier achat ;
- la durée d'un stock ;
- le délai de livraison.

L'app calcule quand recommander et crée automatiquement une quête « Recommander », avec un rappel dans le calendrier. Par exemple, le foin tient 5 semaines et la livraison prend 7 jours : la quête apparaît donc au plus tard 4 semaines après l'achat.

Les gros achats (mazout, palette de pellets) sont reliés aux Provisions de La Moula.

### Sous-onglet : Docs

**Widget : Documents**
L'espace de stockage unique de l'app : documents en pièces jointes, ou liens indiquant où trouver tel ou tel document. Chaque document porte des étiquettes (maison, véto, contrat, justificatif…), et les autres widgets affichent ceux qui les concernent.

**Widget : Contacts utiles**
Propriétaire, plombier, vétérinaire, assurance, etc.

---

## Onglet : La Moula (budget)

Pour la vue d'ensemble et ses graphiques, base-toi sur mes inspirations de la page des finances.

### Sous-onglet : Vue d'ensemble

**Widget : Reste à vivre prévisionnel**, la fonctionnalité indispensable.

Exemple avec des montants fictifs :

| | Montant |
| --- | --- |
| Solde actuel | 2 450 € |
| Factures restantes | − 780 € |
| Budget courses restant | − 250 € |
| Épargne prévue | − 300 € |
| **Disponible prévisionnel** | **1 120 €** |

**Widget : Budget mensuel**, avec trois vues : mois, comparaison entre les mois, et historique annuel.

| Catégorie | Budget fictif | Dépensé | Restant |
| --- | --- | --- | --- |
| Courses | 400 € | 245 € | 155 € |
| Électricité | 150 € | 120 € | 30 € |
| Loisirs | 200 € | 175 € | 25 € |
| Lapins | 100 € | 45 € | 55 € |
| Maison | 250 € | 110 € | 140 € |
| Restaurants | 100 € | 125 € | 🔴 −25 € |

**Widget : Graphiques des dépenses**
Les dépenses par catégorie et leur évolution dans le temps.

### Sous-onglet : Transactions

**Widget : Liste des transactions**
Un CRUD complet :
- ajouter une dépense ou un revenu ;
- modifier et supprimer une transaction ;
- catégoriser les dépenses ;
- ajouter un justificatif ;
- indiquer qui a payé ;
- gérer les virements entre comptes ;
- rechercher et filtrer ;
- importer et exporter les données.

**Widget : Import intelligent**
On part des exports CSV d'Argenta et de Revolut. Une connexion bancaire automatique existe, mais elle demande des démarches : on la garde pour plus tard.

Le fonctionnement :
1. On télécharge son relevé bancaire.
2. On le dépose dans l'application.
3. L'application reconnaît les colonnes.
4. Elle propose une catégorisation.
5. Elle repère les doublons potentiels.
6. On vérifie l'aperçu.
7. On confirme l'import.

On pourra ensuite lui apprendre des règles simples. Par exemple, quand elle reconnaît un marchand déjà catégorisé, elle réutilise la même catégorie.

### Sous-onglet : Comptes

**Widget : Comptes**
Compte courant Argenta d'Eva, compte courant de Gou, Revolut d'Eva, espèces d'Eva, espèces de Gou.

**Widget : Historique des soldes**
L'évolution du solde de chaque compte.

### Sous-onglet : Factures & abonnements

**Widget : Factures**

| Facture | Montant fictif | Échéance | Statut |
| --- | --- | --- | --- |
| Électricité | 120 € | 5 janvier | 🟢 Payée |
| Internet | 55 € | 10 janvier | 🟠 À payer |
| Eau | 40 € | 15 janvier | 🟠 À payer |
| Assurance habitation | 32 € | 18 janvier | 🟠 À payer |
| Basic-Fit | 60 € | 20 janvier | 🔵 Prélèvement prévu |

**Widget : Abonnements**
- Netflix
- Basic-Fit
- Amazon Prime
- Xbox Game Pass nº 1
- Xbox Game Pass nº 2
- Revolut
- Autres à compléter

Chaque facture et chaque abonnement aurait une fréquence, un montant, une date d'échéance, un responsable, un statut et éventuellement un contrat associé.

**Widget : Compteurs d'énergie**
Les relevés de compteurs (électricité, eau, mazout…), saisis via la quête « Relever les compteurs ». Ils donnent un graphique de consommation, relié aux factures correspondantes.

### Sous-onglet : Épargne

**Widget : Comptes épargne**
Compte épargne Argenta d'Eva, compte épargne de Gou.

**Widget : Provisions**
Plutôt que de découvrir au dernier moment qu'il faut racheter du mazout, on prévoit cette dépense petit à petit. On créerait des provisions pour :
- le prochain remplissage de mazout ;
- la prochaine palette de pellets ;
- les frais vétérinaires ;
- la taxe annuelle des déchets ;
- le voyage à La Réunion ;
- les dépenses imprévues.

---

## Onglet : Le Terrier (espace perso)

C'est la partie la plus perso de l'application. Elle a quatre sous-onglets :
- **Player Eva**
- **Player Gou**
- **Nous deux**
- **Usagi** (Obi-Wan & Yuki)

### Sous-onglets : Player Eva / Player Gou

Ce sont les seuls espaces perso de l'app. Chacun choisit, via « Personnaliser », les widgets qu'il veut dans son Player, parmi les widgets perso autorisés : Wishlist, Bibliothèque, Mangathèque, The HELL cycle (Eva), Sport et bien-être, Gaming, Animés.

Les widgets sont déjà tout faits. Par exemple, si Gou ajoute le widget Bibliothèque, il y met ses propres livres. Moi, je peux ajouter le même widget et y mettre les miens.

Chacun peut consulter le Player de l'autre, mais pas le modifier.

Les widgets de cet espace sont plus gros que les autres : réduits, ils montrent un résumé ; ouverts, ils prennent tout l'écran.

Si tu as d'autres idées de widgets, n'hésite pas. C'est déjà pas mal pour le moment, et chaque widget prendra du temps à faire.

#### Widget : Wishlist

Le même widget apparaît dans quatre espaces :
- 🌸 Eva : dans Player Eva
- 🎮 Gou : dans Player Gou
- 🏡 Maison : dans Nous deux. Ce sont les achats qu'on aimerait faire pour notre confort ici.
- 🐰 Obi-Wan et Yuki : dans Usagi. Ce sont des petits extras pour eux, par exemple de nouveaux tapis.

Pour chaque envie :
- une photo ;
- le prix ;
- un lien ;
- la priorité ;
- une description ou des notes ;
- un statut : acheté ou non.

Les wishlists sont visibles par les deux par défaut, parce que c'est intéressant de voir ce que l'autre a mis dans la sienne. Mais chacun peut créer des wishlists privées pour les cadeaux surprises. Par exemple, une wishlist pour l'anniversaire de Gou, que je suis la seule à voir.

Les wishlists des widgets Bibliothèque et Gaming alimentent automatiquement cette wishlist, dans sa version visible ou privée.

#### Widget : Bibliothèque

- **Réduit** : les lectures en cours et le livre du moment.
- **Ouvert** : deux vues.
  - **Étagère** : une vraie étagère virtuelle en bois, illustrée, avec mes livres posés dessus, un peu dans l'esprit Ghibli.
  - **Collection** : une grille classique avec les couvertures, des filtres et les informations essentielles.

On ajoute un livre en scannant son ISBN, et les infos viennent d'Open Library ou de Google Books. Un clic sur un livre ouvre sa fiche, avec ma progression et mon avis.

**Section Statistiques**
- nombre de livres lus ;
- nombre de pages lues ;
- lectures en cours ;
- répartition par genre ;
- livres terminés par mois ;
- livres les mieux notés ;
- séries commencées.

**Section Wishlist de livres**
Elle alimente ma wishlist, ou une wishlist privée si c'est un cadeau pour Gou.

#### Widget : Mangathèque

Ce widget peut être placé dans un Player (collection perso) ou dans Nous deux (collection commune).

Dans le même esprit que la Bibliothèque : on voit les mangas qu'on possède et on suit la progression de la collection (vue encore à définir). Le widget comprend aussi une notation et une liste de favoris.

**Section Tomes manquants**
Pour savoir tout de suite lesquels acheter. Les listes de tomes sont plus difficiles à trouver dans les bases publiques : il faudra peut-être les compléter à la main.

#### Widget : The HELL cycle (Eva)

Un widget facultatif de suivi menstruel, disponible uniquement dans Player Eva. Gou peut le consulter, comme le reste du Player, car c'est aussi intéressant pour lui d'être au courant.

**Section Calendrier menstruel**
- enregistrement du début et de la fin des règles ;
- estimation des prochaines règles.

**Section Suivi quotidien**
- douleurs ;
- humeur ;
- énergie ;
- symptômes personnalisables ;
- notes personnelles.

**Section Statistiques**, recalculées en continu
- historique des cycles ;
- durée moyenne des cycles ;
- durée moyenne des règles.

Import possible des données JSON de l'application Flo.

#### Widget : Sport et bien-être

- **Réduit** : la prochaine séance et l'objectif de la semaine.
- **Ouvert** : les sections ci-dessous.

**Section Profil**
Poids, taille, masse grasse, etc., et objectifs personnels.

**Section Programmes**
- bibliothèque d'exercices ;
- recherche de programmes selon ce qu'on veut travailler (ou une séance full body, etc.) ;
- création de programmes personnalisés, avec le nom des machines à utiliser ;
- planning des séances, qui se répercute dans le calendrier partagé.

**Section Séance en cours**
- suivi des séries, des répétitions et des charges ;
- chronomètre de récupération.

**Section Historique & progression**
- historique des séances ;
- suivi de la progression ;
- objectifs hebdomadaires.

Le widget aura un mode téléphone, pour l'utiliser directement à la salle.

#### Widget : Gaming

Les infos des jeux viennent d'une base publique (RAWG ou IGDB).

**Section Bibliothèque de jeux**
Chaque jeu avec la plateforme sur laquelle il est installé, des filtres par catégorie, etc.

**Section Jeux en cours**
En solo ou avec Gou.

**Section Jeux terminés**
Avec des notes personnelles.

**Section Wishlist de jeux**
Elle est copiée dans la wishlist perso.

#### Widget : Animés

Un widget dans le style de MyAnimeList. Ce n'est pas une plateforme de streaming : on ne regarde pas les épisodes dessus, on s'en sert pour les recenser et s'y retrouver.

**Section Mes listes**
On crée des listes perso pour ne plus s'y perdre (en cours, terminé, en pause, abandonné, à voir). On note l'avancement épisode par épisode, et on donne une note sur 10.

**Section Catalogue**
Un vrai catalogue comme sur MyAnimeList, où l'on peut chercher selon le genre qu'on a envie de regarder. Il s'appuierait sur une base publique d'animés et de films d'animation (AniList ou Jikan).

### Sous-onglet : Nous deux

C'est un espace commun, une sorte de melting-pot, comme un énorme tableau blanc pour plusieurs sujets.

**Widget : Tableau de post-it**
Chacun peut y ajouter des petits mots d'amour, des souvenirs ou des photos. Bref, un beau melting-pot joyeux avec plein de choses. Reste à voir comment l'afficher, car ça peut vite partir en coucougnettes s'il y a trop de choses ! Mais j'aime l'idée que ça ressemble à un tableau qu'on aurait fait à la main : pas juste des petits carrés, mais par exemple avec une écriture plus manuscrite, comme un vrai tableau. À voir.

**Widget : Compteurs de jours**
Par exemple depuis notre toute première rencontre, depuis notre mise en couple, ou avant le départ à La Réunion en juin prochain. On peut en ajouter d'autres.

**Widget : Voyages & escapades**
Pour chaque voyage : compte à rebours, budget (relié aux Provisions), valise à préparer, itinéraire. C'est lui qui alimente « Prochaine escapade » sur le QG. Premier voyage prévu : La Réunion.

**Widget : Idées de dates**
Chacun y ajoute ses idées, et ça remplit notre liste commune.

**Widget : Restos à tester**

**Widget : Road trips**
Nos idées de petits voyages.

**Widget : Générateur de soirées**
Il propose une soirée selon notre budget et notre humeur. Il pioche dans Idées de dates et Restos à tester, et tient compte du budget Loisirs de La Moula.

**Widget : Mangathèque commune**
Le widget Mangathèque, avec notre collection commune.

**Widget : Wishlist Maison**
Le widget Wishlist, dans sa version Maison.

### Sous-onglet : Usagi (Obi-Wan & Yuki)

**Widget : Fiche Obi-Wan** / **Widget : Fiche Yuki**
Une jolie fiche pour chacun : photo, nom, poids actuel, race.

**Widget : Courbe de poids**
L'historique de poids des deux lapins, avec un graphique.

**Widget : Santé**
- derniers rendez-vous chez le vétérinaire ;
- vaccins et leurs dates ;
- traitements prescrits pour l'un ou l'autre, si besoin ;
- historique de santé : petits bobos et opérations.

**Widget : Documents vétérinaires**
Une vue filtrée de l'espace Docs.

**Widget : Coordonnées du vétérinaire**
Une vue filtrée des Contacts utiles.

**Widget : Routines & stocks**
Le compte à rebours du foin (tiré des Stocks) et le rappel de litière tous les 3-4 jours (une quête récurrente).

**Widget : Dépenses & budget**
Une vue filtrée des transactions « Lapins » de La Moula : un graphique des dépenses, la possibilité d'ajouter, modifier et supprimer des dépenses, et le budget mensuel des lapins.

**Widget : Mood & notes du jour**
Un mood tracker pour chacun, et des notes du jour (ex. : « Aujourd'hui, Obi semblait renfrognée et très prostrée »).

**Widget : Fiche gardien**
Une page simplifiée à partager par lien avec la personne qui garde les lapins, par exemple pendant le voyage à La Réunion. Elle n'a pas besoin de compte. On y trouve les soins, les habitudes, le foin, les coordonnées du véto et un contact d'urgence.

**Widget : Wishlist lapins**
Le widget Wishlist, dans sa version Obi-Wan & Yuki.

---

## Phases de développement

1. **Le socle** : connexion Eva / Gou, système de widgets (Personnaliser, espaces autorisés, états réduit et ouvert), bouton « + », QG, Koiffé ?, Quêtes & succès, Stocks, Docs.
2. **Le quotidien** : Miam-miam, La Moula, Usagi.
3. **Le Terrier** : Wishlist et Nous deux d'abord, puis les grands widgets perso un par un (Bibliothèque, Sport, Mangathèque, Gaming, Animés, The HELL cycle).

---



