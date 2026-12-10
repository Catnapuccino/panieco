![Panieco](images/banniere.png)

# Panieco

**Achetez chaque produit là où il est le moins cher.**
Panieco compare les prix de vos courses et vous dit dans quel magasin acheter chaque article de votre liste. Application pour **Windows** et **Android**, en français, pour la **France** et la **Belgique**.

## Les 4 onglets

| Onglet | À quoi il sert |
|---|---|
| **Liste** | Votre liste de courses, classée par rayon (fruits et légumes, crèmerie…), pré-remplie. Rayons repliables. |
| **Plan de courses** | Où acheter quoi, magasin par magasin, avec un trajet limité à quelques magasins. Le panier saute à la fin des courses. |
| **Prix et produits** | Les prix relevés, un catalogue d'environ 300 produits, la recherche et l'ajout d'un prix. Scan de ticket (OCR) modifiable. |
| **Offres de la semaine** | Les promotions regroupées par magasin puis par rayon. |

## Aperçu

<p align="center">
  <img src="images/liste-tel.png" width="23%" alt="Liste">
  <img src="images/plan-tel.png" width="23%" alt="Plan de courses">
  <img src="images/prix-tel.png" width="23%" alt="Prix et produits">
  <img src="images/offres-tel.png" width="23%" alt="Offres de la semaine">
</p>

Sur ordinateur (Windows) :

<p align="center">
  <img src="images/plan-pc.png" width="48%" alt="Plan de courses sur PC">
  <img src="images/offres-pc.png" width="48%" alt="Offres de la semaine sur PC">
</p>

Réglages en rubriques, trois thèmes (Par défaut, Sombre, Clair) et foyer par QR code :

<p align="center">
  <img src="images/reglages-tel.png" width="23%" alt="Réglages">
  <img src="images/theme-sombre-tel.png" width="23%" alt="Thème sombre">
  <img src="images/theme-clair-tel.png" width="23%" alt="Thème clair">
  <img src="images/foyer-tel.png" width="23%" alt="Foyer par QR code">
</p>

## Points forts

- **Simple pour un novice** : 4 onglets, un tutoriel au premier lancement, une fenêtre « Nouveautés » après chaque mise à jour.
- **Une fiche pour chaque produit** : prix dans chaque magasin (le moins cher en premier), historique et graphique de prix, modification du produit.
- **Alertes de baisse de prix** : une notification quand un produit de votre Liste devient moins cher (désactivable).
- **Listes modèles** : créez des listes toutes faites (« semaine type ») et ajoutez-les à la Liste en un geste.
- **Parcours en étapes** : distance et durée par étape (à pied, vélo, voiture), navigation Maps ou Waze.
- **Alerte « Prix manquants »** : le plan vous signale les produits de la Liste qui n'ont pas encore de prix récent.
- **Liste compacte, avec unités** (kg, g, L…) pour chaque produit.
- **Foyer par QR code** : un appareil crée le foyer, l'autre scanne le code ; la Liste, le panier et les prix se synchronisent automatiquement. Les nouveaux articles d'un autre appareil sont des propositions que vous acceptez. Réglages, promos et lieux ne sont jamais partagés.
- **Dictée vocale et widget** (Android) : dictez vos produits, gardez ce qu'il reste à acheter sur l'écran d'accueil.
- **Partage de la Liste** par SMS, WhatsApp ou texte copié.
- **Trois thèmes** : Par défaut (ardoise et orange), Sombre et Clair.
- Magasin préféré par enseigne, rayon de détection réglable (3 à 50 km).
- Mises à jour des prix automatiques une fois par jour (désactivable), y compris en arrière-plan sur Android ; fonctionnement hors ligne clair avec la date des prix.
- Sauvegarde automatique, avec 5 restaurations possibles.
- Vos données restent sur votre appareil.

## D'où viennent les prix et les magasins

Panieco n'invente aucun prix et ne vend aucune donnée. Voici d'où vient chaque information :

- **Promotions Lidl et Aldi** (France et Belgique) : lues sur les pages d'offres publiques des sites de ces enseignes, une fois par jour, sans rien contourner.
- **Prix de tous les jours** : [Open Prices](https://prices.openfoodfacts.org/), la base de prix ouverte d'Open Food Facts, alimentée par la communauté (licences ODbL / DbCL). Un prix n'est pas forcément actuel : Panieco affiche sa date.
- **Produits et codes-barres** : [Open Food Facts](https://world.openfoodfacts.org/).
- **Magasins, adresses, cartes et itinéraires** : © contributeurs [OpenStreetMap](https://www.openstreetmap.org/copyright) (licence ODbL). La liste des supermarchés de France et de Belgique est intégrée à l'application (extraite via Geofabrik), donc elle fonctionne sans connexion.
- **Vos propres relevés** : tickets de caisse scannés, prix saisis à la main, pages web publiques que vous importez vous-même.

Les marques citées appartiennent à leurs propriétaires ; Panieco n'est affilié à aucune enseigne.

## Installer

1. Ouvrez la [dernière version](https://github.com/Catnapuccino/panieco/releases/latest).
2. **Android** : téléchargez le fichier `.apk` et ouvrez-le (autorisez l'installation depuis ce navigateur si Android le demande).
3. **Windows** : téléchargez le `.zip`, décompressez-le et lancez `Panieco.exe` (gardez le dossier `tesseract` à côté).

Panieco vérifie une fois par jour s'il existe une nouvelle version et vous propose de la télécharger. Après la mise à jour, vos données sont conservées.

## Support

Une question, un bug ? Écrivez à panieco.support@gmail.com ou utilisez le bouton « Support » dans l'application.

## Code source et licence

Le code est disponible dans [panieco-source](https://github.com/Catnapuccino/panieco-source), sous licence [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) : usage personnel libre, **revente interdite**. Les améliorations sont les bienvenues : proposez-les par un *fork* et une *pull request* (voir `CONTRIBUTING.md`).

Auteur : Catnapuccino
