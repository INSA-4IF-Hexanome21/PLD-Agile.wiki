# Glossaire (FR)

* **Carte (Map)** : représentation du réseau urbain composé d’**intersections** (nœuds) et de **tronçons** (arêtes).
* **Intersection** : point géolocalisé (latitude, longitude) identifié par un ID unique.
* **Tronçon (Segment)** : route orientée entre deux intersections, avec **nom** et **longueur (m)**.
* **Entrepôt (Warehouse)** : adresse de départ/arrivée de chaque tournée.
* **Coursier** : agent effectuant les tournées à vélo.
* **Demande (Request)** : paire **Pickup** (retrait) + **Delivery** (livraison) avec durées de service (en s ou min).
* **Pickup** : lieu où le colis est pris en charge (doit être visité **avant** la livraison correspondante).
* **Delivery** : lieu où le colis est déposé.
* **Tournée** : séquence ordonnée de visites (entrepôt → pickups/deliveries → entrepôt) pour **un coursier**.
* **Fenêtre horaire (si ajoutée plus tard)** : plage temporelle autorisée pour desservir un point.
* **Durée de service** : temps passé sur place (chargement/déchargement) au pickup/delivery.
* **Calculateur d’itinéraires** : composant qui construit/optimise la tournée courante à chaque nouvelle demande.
* **Vitesse moyenne** : 15 km/h (constante du système, utilisée pour estimer les temps de trajet).
* **Coût/objectif** : heure d’arrivée finale à l’entrepôt (à **minimiser**).
* **Affectation** : sélection du coursier qui prend en charge une nouvelle demande.
* **Rejet de demande** : impossibilité de satisfaire les contraintes avec les coursiers disponibles.
* **Sauvegarde/Chargement de tournées** : export/import de tournées vers/depuis un fichier.
* **Affichage des détails** : pour chaque point : adresse, **heure d’arrivée**, **heure de départ**.
* **Itération (Agile)** : cycle court livrant des fonctionnalités incrémentales + documentation.