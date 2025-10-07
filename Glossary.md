# Glossaire (FR)

> Projet : optimisation de tournées de **pickup & delivery** à vélo, avec carte chargée depuis un **fichier XML**, départ de l’**entrepôt** à **08:00**, vitesse des coursiers **15 km/h**, objectif : **minimiser l’heure d’arrivée** finale à l’entrepôt.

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

---

# Fichier XML (structure & exemple)

## Champs attendus

* **Intersections** : id, latitude, longitude
* **Tronçons** : from, to, name, length (m)
* **Entrepôt** : adresse/référence d’intersection
* (**Optionnel projet**) **Demandes** : id, pickupNodeId, deliveryNodeId, servicePickup, serviceDelivery

## Exemple minimal

```xml
<map>
  <warehouse nodeId="42" departureTime="08:00"/>
  <intersections>
    <intersection id="1" lat="45.763" lon="4.835"/>
    <intersection id="2" lat="45.764" lon="4.836"/>
    <intersection id="42" lat="45.760" lon="4.830"/> <!-- entrepôt -->
  </intersections>
  <segments>
    <segment from="1" to="2" name="Rue de la Paix" length="120"/>
    <segment from="2" to="42" name="Av. Centrale" length="350"/>
  </segments>
  <requests>
    <request id="R1" pickupNodeId="1" deliveryNodeId="2"
             servicePickup="120" serviceDelivery="90"/>
  </requests>
</map>
```

**Règles clés**

* La vitesse des coursiers est **fixe : 15 km/h** → convertir en m/s pour les temps.
* La tournée part à **08:00** depuis l’entrepôt et doit y **revenir**.
* **Pickup avant Delivery** pour chaque demande.
* À chaque nouvelle demande, recalcul de la **meilleure** tournée pour le coursier sélectionné.
* Si aucune solution : proposer un **autre coursier**, sinon **rejeter** la demande.

---

# Personas (FR)

**P1 – Camille, Dispatcheuse (Opératrice)**

* **Objectif** : intégrer rapidement les nouvelles demandes, équilibrer la charge entre coursiers, tenir les délais.
* **Besoins** : chargement rapide de la carte XML, affectation simple d’un coursier, retour visuel clair des tournées et des heures.
* **Douleurs** : recalculs lents, interface confuse, absence d’alertes lorsqu’une demande devient infaisable.
* **Succès** : visibilité des itinéraires, export de tournées pour partage, historique des décisions.

**P2 – Yanis, Coursier**

* **Objectif** : suivre un itinéraire fiable, limiter les détours, respecter les créneaux et finir à l’heure.
* **Besoins** : liste ordonnée des étapes, heures d’arrivée/départ prévues, distances estimées, éventuels avertissements.
* **Douleurs** : informations incomplètes, recalcul tardif après nouvelle demande, surcharge de points.
* **Succès** : tournée faisable, temps morts réduits, retour au dépôt à l’heure.

**P3 – Léa, Cliente (Commerçante)**

* **Objectif** : enlèvement et livraison ponctuels, visibilité de la plage de passage.
* **Besoins** : confirmation rapide, estimations crédibles, possibilité d’annuler/modifier tôt.
* **Douleurs** : créneau vague, retards non communiqués.
* **Succès** : pickup respecté, livraison à l’heure, communication claire.

---

# Diagramme de cas d’utilisation (UML)

```mermaid
%% Diagramme de cas d’utilisation (simplifié)
flowchart LR
  subgraph Acteurs
    A[Opérateur/Dispatcheur]
    C[Coursier]
  end

  subgraph Système
    UC1((Charger la carte XML))
    UC2((Afficher la carte))
    UC3((Définir le nombre de coursiers))
    UC4((Saisir une demande Pickup/Delivery))
    UC5((Calculer la meilleure tournée))
    UC6((Affecter à un autre coursier))
    UC7((Afficher heures d'arrivée/départ))
    UC8((Sauvegarder les tournées))
    UC9((Restaurer des tournées))
  end

  A --> UC1
  A --> UC2
  A --> UC3
  A --> UC4
  A --> UC5
  A --> UC6
  A --> UC7
  A --> UC8
  A --> UC9
  C --> UC7

  UC4 --> UC5
  UC5 --> UC6
```

## Brève description des cas d’utilisation

* **UC1 — Charger la carte XML** : importer la map (intersections, tronçons, entrepôt) et valider le format.
* **UC2 — Afficher la carte** : rendu graphique des nœuds/segments, zoom/pan.
* **UC3 — Définir le nombre de coursiers** : ajuster dynamiquement les ressources.
* **UC4 — Saisir une demande** : sélectionner le coursier, le pickup, la delivery et les durées.
* **UC5 — Calculer la meilleure tournée** : optimiser la séquence en minimisant l’heure d’arrivée finale.
* **UC6 — Affecter à un autre coursier** : si contraintes non satisfaites, réassigner ou **rejeter**.
* **UC7 — Afficher heures d’arrivée/départ** : détailler le planning de visite par point.
* **UC8 — Sauvegarder les tournées** : exporter l’état courant vers un fichier.
* **UC9 — Restaurer des tournées** : réimporter un état sauvegardé pour reprise.

---

# Notes d’architecture (bref)

* **Modèle** : graphe orienté (intersections, segments) + entités Demande, Pickup, Delivery, Tournée, Coursier.
* **Service d’optimisation** : stratégie remplaçable (ex. TSP basique, DP, Tabu Search).
* **Contrôleur** : réagit aux entrées (nouvelle demande, changement de coursier), déclenche le recalcul.
* **Vue** : carte + panneaux de détails (liste d’étapes, heures, distances), sauvegarde/chargement.

# Règles de validation

* Pickup i **avant** Delivery i.
* Départ entrepôt à **08:00**, retour obligatoire.
* Vitesse fixe 15 km/h pour estimer temps de trajet.
* Si **aucune solution** pour le coursier choisi → proposer **autre coursier** → sinon **rejeter** la demande.
