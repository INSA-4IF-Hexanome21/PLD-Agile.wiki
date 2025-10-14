* Carte : représentation du réseau urbain composé de noeuds et de tronçons.
* Noeud : point géolocalisé (latitude, longitude) identifié par un ID unique.
* Tronçon : route entre deux noeud, avec nom et longueur (m).
* Site : Noeud qui sera utiliés pour le calcul d'un trajet
* Entrepôt: Noeud de départ/arrivée de chaque trajet.
* Livreur : agent effectuant les trajets à vélo.
* Demande : paire Pickup (retrait) + Delivery (livraison) avec durées de service (en s ou min).
* Pickup : Site où le colis est pris en charge (doit être visité avant la livraison correspondante).
* Delivery : Site où le colis est déposé.
* Trajet : suite ordonnée de visites (entrepôt → pickups/deliveries → entrepôt) pour un coursier.
* Fenêtre horaire (si ajoutée plus tard) : plage temporelle autorisée pour desservir un point.
* Durée de service : temps passé sur place (chargement/déchargement) au pickup/delivery.
* Calculateur d’itinéraires : composant qui construit/optimise le trajet courant à chaque nouvelle demande.
* Vitesse moyenne : 15 km/h (constante du système, utilisée pour estimer les temps de trajet).
* Coût/objectif : heure d’arrivée finale à l’entrepôt (à minimiser).
* Affectation : sélection du coursier qui prend en charge une nouvelle demande.
* Rejet de demande : impossibilité de satisfaire les contraintes avec les coursiers disponibles.
* Sauvegarde/Chargement de tournées : export/import de trajet vers/depuis un fichier.
* Affichage des détails : pour chaque point : adresse, heure d’arrivée, heure de départ.
* Itération (Agile) : cycle court livrant des fonctionnalités incrémentales + documentation.
* Graphe : Ensemble de noeuds et de tronçons organisé sous forme de liste d'adjacence7
* Graphe Total : Graphe représentant le plan charger par l'utilisateur
* Graphe Livraison : Sous graphe du graphe total ne conservant que les Sites utiles pour le calcul d'un plus court trajet