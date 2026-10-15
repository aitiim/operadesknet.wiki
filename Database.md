Principales tables et attributs

• CLIENT

	• id_client (Clé primaire)
	• nom, prenom
	• email, telephone
	• adresse, nationalite, numero_piece_identite

• CATEGORIE_CHAMBRE (Type de chambre : ex. Single, Double, Suite)

	• id_categorie (Clé primaire)
	• libelle (ex: Double Deluxe)
	• prix_base_nuit
	• capacite_max (Nombre de personnes)

• CHAMBRE

	• id_chambre (Clé primaire)
	• numero_chambre (ex: [1](https://blog.hubspot.fr/marketing/fiche-reservation-hotel)01, [2](https://www.youtube.com/shorts/8SQNIJkXQRg)04)
	• id_categorie (Clé étrangère vers CATEGORIE_CHAMBRE)
	• statut (Disponible,occupée, en maintenance)

• RESERVATION

	• id_reservation (Clé primaire)
	• id_client (Clé étrangère vers CLIENT)
	• date_reservation
	• date_arrivee (Check-in)
	• date_depart (Check-out)
	• statut_reservation (Confirmée, annulée, en attente)
	• prix_total

• RESERVATION_CHAMBRE (Table d'association pour lier une réservation à une ou plusieurs chambres)

	• id_reservation (Clé étrangère)
	• id_chambre (Clé étrangère)
	• prix_nuit_applique

• PAIEMENT

	• id_paiement (Clé primaire)
	• id_reservation (Clé étrangère)
	• date_paiement
	• montant
	• mode_paiement (Carte bancaire, espèces, virement)