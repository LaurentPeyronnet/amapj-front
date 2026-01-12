# AMAPJ Front - Extracteur Web AMAPJ

Application web 100% client-side pour visualiser et analyser les données des backups AMAPJ (`.script`).

## 🎯 Objectif

Interroger les backups AMAPJ via une interface web locale, sans installation ni serveur, pour visualiser le planning des distributions et analyser l'activité de l'AMAP.

## ✨ Fonctionnalités

| CU | Description |
|----|-------------|
| **CU-1** | **Import** - Glisser-déposer un fichier `.script`, parsing automatique des données |
| **CU-2** | **Planning** - Tableau matriciel des distributions (dates × producteurs) avec filtrage |
| **CU-3** | **Catalogue** - Fiches producteurs avec produits, prix et descriptions |
| **CU-4** | **Carte** - Géolocalisation des producteurs sur OpenStreetMap |
| **CU-5** | **Saisonnalité** - Heatmap des périodes de livraison par producteur |
| **CU-6** | **Statistiques** - Évolution des adhérents et contrats par année |

## 🔒 Contraintes

- **100% Client-Side** : Traitement local en RAM, aucun upload
- **Zéro Dépendance** : Fichier HTML unique, aucune installation requise
- **RGPD Compliant** : Données volatiles à la fermeture de l'onglet

## 🚀 Utilisation

1. Ouvrir `index.html` dans un navigateur moderne
2. Glisser-déposer un fichier backup `.script` AMAPJ
3. Naviguer entre les vues : Planning, Producteurs, Statistiques

## 📁 Structure

```
amapj-front/
└── index.html    # Application complète (HTML + CSS + JS)
```

## 🛠️ Technologies

- HTML5 / CSS3 / JavaScript ES6+
- [Leaflet](https://leafletjs.com/) pour la cartographie
- [Nominatim](https://nominatim.org/) pour le géocodage

## 📄 Licence

MIT

## 👤 Auteur

Laurent Peyronnet

