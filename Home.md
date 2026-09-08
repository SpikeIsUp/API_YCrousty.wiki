Welcome to the API_YCrousty wiki!


SQL:

RESTAURANT (id_restaurant, nom, ville, adresse, est_ouvert, horaires, contact)

UTILISATEUR (id_utilisateur, prenom, nom, identifiant, mdp_hash, role, #id_restaurant)

PRODUIT (id_produit, nom, image, description, categorie, prix, est_disponible, #id_restaurant)

PRODUIT_INGREDIENT (id_ingredient, libelle, #id_produit)

COMMANDE (id_commande, numero_commande, date_creation, prix_total, statut, mode_retrait,
          nom_client, email_client, #id_restaurant)

LIGNE_COMMANDE (id_ligne, quantite, prix_unitaire, #id_commande, #id_produit)