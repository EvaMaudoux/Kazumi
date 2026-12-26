# Architecture proposée et critères de livraison

PWA française mobile et ordinateur, TypeScript, interface statique Cloudflare Pages, Supabase PostgreSQL, Auth et Storage en région européenne si retenu. Aucun service payant ou API IA obligatoire. Cibler iPhone et ordinateur. Vérifier la PWA sur les iPhone avant déploiement.

## Première livraison

1. Deux comptes sur invitation, inscriptions publiques fermées. Tables foyers, membres, événements, quêtes et réalisations. Accès par foyer et propriétaire contrôlé côté base par RLS sur toutes les opérations. Interdire la modification libre des appartenances. Fichiers privés avec règles équivalentes. Aucun secret serveur dans le client.
2. Agenda et quêtes sur deux appareils, thèmes clair et sombre. Dates locales pour journées entières et fuseau Europe/Brussels pour rappels. Afficher en attente, enregistré ou échec. Conserver un brouillon en cas de coupure, prévenir les conflits entre appareils. Ne pas mettre les contenus privés en cache partagé. Rappels internes puis notifications facultatives selon les téléphones. Masquer les détails sensibles sur écran verrouillé.
3. Budget en centimes EUR, dates et montants inconnus laissés vides. La Moula est commune. Les deux membres peuvent consulter et modifier les comptes indépendamment du titulaire. Appliquer les permissions aussi aux transactions, totaux, recherches, pièces jointes et exports. Ajouter cuisine et fiches lapins puis loisirs selon usage.
4. Sauvegardes chiffrées hors hébergeur, base et fichiers séparément, avec manifeste et procédure de rétablissement des comptes et droits. Proposer export quotidien automatisé sur appareil personnel disponible, rotation et alerte si trop ancien. Confirmer la destination et la récupération des clés. Tester la restauration dans un environnement isolé avant toute donnée sensible. Surveiller les quotas et la mise en pause. Aucun original unique dans le service.

## Tests bloquants

- Créer une quête sur téléphone, la retrouver sur PC après déconnexion, reconnexion et effacement des données navigateur. Cocher sur PC et vérifier sur téléphone. Réessayer hors ligne sans faux succès ou duplication.
- Vérifier les refus de lecture et écriture entre utilisateurs sur éléments privés, pièces jointes incluses, et pour un tiers sans appartenance. Tester aussi les liens directs et les exports.
- Restaurer un jeu de test et comparer les enregistrements, fichiers et autorisations. Tester le changement d’heure et les récurrences. Importer deux fois le même extrait sans doubler une dépense.
- Avant livraison, noter les tests passés, les limites, la dernière restauration et la procédure de secours.

Références à revérifier avant mise en ligne

- https://supabase.com/pricing
- https://supabase.com/docs/guides/platform/backups
- https://supabase.com/docs/guides/storage/buckets/fundamentals
- https://developers.cloudflare.com/pages/functions/pricing/


## Tests des réglages et imports

- Renommer une catégorie utilisée, vérifier que les transactions et totaux restent identiques. Archiver la catégorie puis relire l’historique.
- Réordonner les widgets sur iPhone. Vérifier leur ordre sur ordinateur avec le même profil et l’indépendance du second profil.
- Tester les droits communs de La Moula, le cycle en lecture seule pour Gou et la confidentialité des éléments privés dans chaque vue dérivée. Aucune visibilité supplémentaire pour l’administrateur du foyer.
- Examiner un exemple Flo anonymisé avant de figer le mapping. Prévisualiser les champs et conflits. Réimporter deux fois le même extrait et vérifier les doublons, corrections manuelles et accès de Gou. Exclure les détails privés des journaux, notifications et exports partagés.


## Disposition par membre

Enregistrer les préférences par membre et par page, avec l’ordre, la visibilité et la taille des widgets. Les règles d’accès à la disposition permettent à chacun de modifier uniquement la sienne. Les fiches communes restent rattachées au foyer. Le retrait d’un widget ne doit déclencher aucune suppression des fiches associées.

Vérifier sur deux sessions que si Eva masque la liste de courses, Gou peut encore cocher un article. Quand Eva remet le widget, elle retrouve cet article coché. Vérifier également la restauration du défilement et du focus à la fermeture de chaque mode d’ouverture.

## Surveillance de la future base gratuite

À activer au raccordement de Supabase. Conserver uniquement la date de la dernière requête utilisateur réussie sur la base du foyer. Prévoir un contrôle quotidien externe indépendant de l’ouverture de la PWA. Après cinq jours sans activité, prévenir Eva une fois, sans contenu personnel dans la notification. Réarmer après reprise. Tester le cas sans activité et les échecs de collecte. Ce rappel ne garantit pas la disponibilité du service. Conserver les alertes Supabase et les sauvegardes séparées.
